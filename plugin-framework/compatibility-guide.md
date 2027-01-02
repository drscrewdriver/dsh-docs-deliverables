# DSH 插件兼容性适配指南

> 适用场景：你的插件需要跨 DSH 版本兼容（0.1.0-rc.7 ~ 0.1.5-alpha.1+）。
> 基于 `dsh-tidychat` 实际适配经验 + 各版本 CHANGELOG 分析整理。

---

## 一、问题背景

DSH 在 **0.1.2-alpha.1 → 0.1.2-alpha.2** 之间对 `dsh-settings` 包做了 breaking change：

| 变更项 | 0.1.0-rc.7 / 0.1.1-rc.x | 0.1.2-alpha.2+ / 0.1.2-rc.1 |
|---|---|---|
| `dsh-settings` 导出的函数 | `installSettingsSection`、`settingsNamespace` | **被移除** |
| 宿主注册 settings 的方式 | 从 `dsh-settings` 导入函数后调用 | `ctx.settings.installSection(owner, ns, schema, entry, hooks)` |

**结果**：0.1.2+ 的 DSH 中，直接 `import { installSettingsSection } from '@deepseek-ai/dsh-settings'` 会报 `Failed to load plugins`，因为导出符号不存在。

---

## 二、核心适配模式：运行时检测 + 双 API 回退

### 2.1 原理

两种注册 API 在所有目标版本（0.1.0-rc.7 ~ 0.1.2-rc.1）中都存在**至少一个**可用路径：

| DSH 版本 | `ctx.settings.installSection` | `ctx.settings.register` |
|---|---|---|
| **0.1.0-rc.7 / 0.1.1-rc.x** | ❌ 不存在 | ✅ 存在 |
| **0.1.2-alpha.2+ / 0.1.2-rc.1** | ✅ 存在 | ✅ 也存在（保留） |

**关键发现**：`register` 方法在**所有目标版本**中都存在，`installSection` 只在 0.1.2+ 出现。因此策略是：

1. **优先** `installSection`（0.1.2+ 的新行为，保持语义一致）
2. **回退** `register`（所有旧版本都能用）
3. **静默跳过**（极端情况，两者都不存在时插件仍不崩溃）

### 2.2 示例代码：settings 注册

#### ❌ 旧写法（仅兼容 0.1.0-rc.7 ~ 0.1.2-rc.1 的早期，0.1.2+ 会报错）

```typescript
// src/index.ts
import { installSettingsSection, settingsNamespace } from '@deepseek-ai/dsh-settings'
import z from 'schemastery'

export const MY_NS = settingsNamespace('myplugin')

export const Config: z<MyConfig> = z.object({
  enabled: z.boolean().default(true),
})

export function apply(ctx: any): void {
  // 在 0.1.2+ 中，installSettingsSection 不存在 → 模块加载失败
  installSettingsSection(ctx, MY_NS, Config, {}, {
    setSource: () => {},
    onChange: () => {},
  })
}
```

#### ✅ 新写法（兼容所有版本：0.1.0-rc.7 ~ 0.1.2-rc.1）

```typescript
// src/index.ts
import type { Context } from '@deepseek-ai/cordis'
import z from 'schemastery'

// v0.1.3-alpha.1 起 settings 用小写连字符字符串命名空间，
// 不再需要 settingsNamespace() 包装。
export const MY_NS = 'myplugin' as const

export const Config: z<MyConfig> = z.object({
  enabled: z.boolean().default(true),
})

export const inject: string[] = []

export function apply(ctx: Context, config?: MyConfig): void {
  // 通过 cordis inject 拿到宿主的 settings 模块
  ctx.inject(['settings'], (settingsCtx: any) => {
    const settings = settingsCtx.settings

    // 优先使用 0.1.2+ 的新 API
    if (typeof settings?.installSection === 'function') {
      settings.installSection(ctx, MY_NS, Config, config ?? {}, {
        setSource: () => {},
        onChange: () => {},
      })
    }
    // 回退到所有版本都存在的旧 API
    else if (typeof settings?.register === 'function') {
      settings.register(MY_NS, Config, { base: config ?? {} })
    }
    // 静默跳过：极端旧版本无 register，插件仍能加载，只是没有 settings 面板
  })
}
```

### 2.3 行为对比

| 方面 | `installSection`（0.1.2+） | `register`（所有版本） |
|---|---|---|
| 参数签名 | `(owner, ns, schema, entry, hooks)` | `(ns, schema, { base })` |
| 命名空间 | 字符串字面量 `'myplugin'` | 字符串字面量 `'myplugin'` |
| 默认配置 | `entry` 参数传入 | `{ base: entry }` 传入 |
| hooks | `{ setSource, onChange }` | 不适用 |

> **注意**：`register` 不需要 `setSource`/`onChange`，它只传入 `{ base }`。插件实际读取配置走的是浏览器半的 `settingsScope.bind({ namespace })`。

---

## 三、命名空间注册方式的变化

### 3.1 旧版：通过 `settingsNamespace()` 包装

```typescript
// 0.1.0-rc.7 ~ 0.1.1-rc.x 的旧写法
import { settingsNamespace } from '@deepseek-ai/dsh-settings'

export const MY_NS = settingsNamespace('myplugin')
// → MY_NS 是一个 Symbol 或特殊对象，内部编码命名空间字符串
```

### 3.2 新版：直接使用字符串字面量

```typescript
// v0.1.3-alpha.1 起，settings 模块改用字符串命名空间
export const MY_NS = 'myplugin' as const
```

**两者在浏览器半读取时等价**：

```typescript
// 浏览器半（client/index.ts）— 两种写法读取方式不变
const settingsFace = ctx.get('webUiSettings') ?? ctx.get('settingsScope')
const settingsScope = settingsFace?.bind({ namespace: 'myplugin' })
// namespace 传的是原始字符串，新旧 host 半都能正确路由
```

---

## 四、slot 注册兼容

DSH 的 slot 系统在 0.1.0-rc.7 起已由 list 改为 keyed，这一变更在 v0.2.6 中已验证稳定：

### 4.1 settings 面板插件卡片

```typescript
// 注册到 settings.plugin.item keyed 槽（所有目标版本）
ctx.slots.inject('settings.plugin.item', () =>
  ctx.slots.register(
    {
      name: 'settings.plugin.item',
      key: 'myplugin',       // keyed 槽用 key，不用 id
      order: 100,
      inject: () => ({}),
    },
    MySettingsCard,          // React 组件
  ),
)
```

### 4.2 会话头插槽

```typescript
// 注册到 conversation.session.header.utilities（所有目标版本）
ctx.slots.inject('conversation.session.header.utilities', () =>
  ctx.slots.register(
    {
      name: 'conversation.session.header.utilities',
      id: 'myplugin-nav',    // 组件实例 id
      order: 100,
    },
    MyNavComponent,
  ),
)
```

> **注意**：`key` 用于命名空间级分发（settings 面板），`id` 用于组件实例标识。两者不混用。

---

## 五、DOM 锚点兼容

DSH 的 DOM 属性契约在所有目标版本中保持稳定。你的插件应基于**语义属性**定位，而非编译期 hash 类名：

```typescript
// 所有目标版本一致的 DOM 锚点
const CONVERSATION_SCROLL = '[data-conversation-scroll]'    // 滚动容器
const ANCHOR_KEY = '[data-chat-anchor-key]'                  // 消息锚点
const FLOW_KIND = (el: Element) => el.getAttribute('data-chat-flow-kind')
const VARIANT_THINK = '[data-variant="think"]'               // 思考块
const COMPOSER_CARD = '[data-composer-card]'                 // 输入框

// 示例：定位滚动容器
const findScrollContainer = () => document.querySelector('[data-conversation-scroll]')

// 示例：获取会话容器内所有锚点行
const scopedRows = (selector: string): Element[] => {
  const container = findScrollContainer()
  return Array.from((container ?? document).querySelectorAll(selector))
}
```

### 新增的 flow-kind 类型（0.1.2+ 可能出现）

| `data-chat-flow-kind` | 说明 | 处理建议 |
|---|---|---|
| `user` | 用户消息 | 保留，导航锚点 |
| `think` | 思考块（含 `data-variant="think"`） | 折叠 |
| `tool-call` | 工具调用 | 折叠 |
| `assistant-step` | 助手步骤 | 区分有无正文 |
| `turn-tail` | 回合尾部计时 | 提取用时信息 |
| `model-retry` | 已重试模型请求 | **0.1.2+ 新增**，应归入折叠 |
| `context` | 上下文注入 | 折叠或隐藏 |

---

## 六、语义色 Token 兼容

DSH 的语义色 token 在所有目标版本中保持一致：

```css
/* ✅ 使用语义 token，不硬编码颜色 */

/* 正文/辅助文字色 */
color: var(--dsw-alias-label-primary, #222);
color: var(--dsw-alias-label-secondary, #666);
color: var(--dsw-alias-label-tertiary, #999);
color: var(--dsw-alias-label-caption, rgba(127,127,127,0.5));

/* 背景层 */
background: var(--dsw-alias-bg-layer-3, #fff);

/* 边框 */
border-color: var(--dsw-alias-border-l2, rgba(128,128,128,0.3));

/* 品牌/强调色 */
color: var(--dsw-alias-state-business-primary, #3b82f6);
```

> **原则**：所有颜色通过 `var(--dsw-alias-*, fallback)` 引用，不做 `prefers-color-scheme` 或 `body[data-ds-dark-theme]` 硬编码检测。

---

## 七、资源清理（plugin lifecycle）

所有副作用必须在 `ctx.effect` 内登记，插件卸载时自动清理：

```typescript
export function apply(ctx: any): void {
  const disposers: Array<() => void> = []

  // 登记一次性资源
  const track = (dispose: () => void): (() => void) => {
    disposers.push(dispose)
    return () => {
      const i = disposers.indexOf(dispose)
      if (i >= 0) disposers.splice(i, 1)
    }
  }

  // 在插件卸载时统一清理
  ctx.effect(() => () => {
    for (const d of disposers.splice(0)) {
      try { d() } catch { /* ignore */ }
    }
  })

  // 示例：MutationObserver
  const obs = new MutationObserver(callback)
  const disposer = track(() => obs.disconnect())

  // 示例：CSS style 注入（卸载时移除）
  ctx.effect(() => {
    const tag = document.createElement('style')
    tag.textContent = CSS
    document.head.appendChild(tag)
    return () => tag.remove()
  })

  // 示例：MutationObserver 观察主题变化 → 清理时移除
  ctx.effect(() => {
    const themeObs = new MutationObserver(() => { recomputeTheme() })
    themeObs.observe(document.documentElement, {
      attributes: true,
      attributeFilter: ['class', 'style', 'data-theme'],
    })
    return () => {
      themeObs.disconnect()
      // 清理写入 :root 的临时 CSS 变量，不污染宿主
      document.documentElement.style.removeProperty('--myplugin-theme-color')
    }
  })
}
```

---

## 八、默认值调整建议

当你的插件功能可能与 DSH 0.1.2+ 原生功能冲突时，**将冲突功能的默认值改为 `false`**：

```typescript
export const Config: z<MyConfig> = z.object({
  // 如果你的折叠逻辑与 DSH 0.1.2 原生折叠冲突 → 默认 false
  fold: z.boolean().default(false),

  // 如果你的自动加载与 DSH 0.1.2 原生加载冲突 → 默认 false
  autoLoad: z.boolean().default(false),

  // 如果你的导航条与 DSH 0.1.2 原生 TurnNavigator 冲突 → 默认 false
  navigator: z.boolean().default(false),

  // 没有冲突的功能保持默认 true
  highlight: z.boolean().default(true),
})
```

用户仍可在「设置 → 插件配置」面板中手动开启，但首次安装不会与官方功能打架。

---

## 九、完整模板

将以上模式整合为一个可直接复用的模板：

```typescript
// src/index.ts — Host 半
import type { Context } from '@deepseek-ai/cordis'
import z from 'schemastery'

export const PLUGIN_NS = 'myplugin' as const

export interface MyConfig {
  enabled?: boolean
  featureA?: boolean
  featureB?: boolean
}

export const Config: z<MyConfig> = z.object({
  enabled: z.boolean().default(true),
  featureA: z.boolean().default(false),   // 与 0.1.2+ 原生冲突
  featureB: z.boolean().default(true),
})

export const inject: string[] = []

export function apply(ctx: Context, config?: MyConfig): void {
  // ===== Settings 注册：运行时检测 API =====
  ctx.inject(['settings'], (settingsCtx: any) => {
    const settings = settingsCtx.settings
    if (typeof settings?.installSection === 'function') {
      settings.installSection(ctx, PLUGIN_NS, Config, config ?? {}, {
        setSource: () => {},
        onChange: () => {},
      })
    } else if (typeof settings?.register === 'function') {
      settings.register(PLUGIN_NS, Config, { base: config ?? {} })
    }
  })
}
```

```typescript
// src/client/index.ts — Browser 半
import * as React from 'react'

export const inject = ['slots', 'sessions'] as const

export function apply(ctx: any): void {
  // CSS 注入（自动清理）
  ctx.effect(() => {
    const tag = document.createElement('style')
    tag.textContent = CSS
    document.head.appendChild(tag)
    return () => tag.remove()
  })

  // Settings 读取 + 订阅（即时生效）
  const config: MyConfig = { enabled: true, featureA: false, featureB: true }
  let settingsScope: any = null
  const settingsFace = ctx.get('webUiSettings') ?? ctx.get('settingsScope')
  if (settingsFace !== undefined && typeof settingsFace.bind === 'function') {
    try { settingsScope = settingsFace.bind({ namespace: PLUGIN_NS }) } catch { settingsScope = null }
  }

  if (settingsScope !== null) {
    // 读快照
    try {
      const snap = settingsScope.getSnapshot()
      if (snap?.status === 'ready' && snap.value) {
        config.enabled = snap.value.enabled ?? true
        config.featureA = snap.value.featureA ?? false
        config.featureB = snap.value.featureB ?? true
      }
    } catch { /* keep defaults */ }

    // 订阅变更
    ctx.effect(() => {
      let unsub: () => void = () => {}
      try { unsub = settingsScope.subscribe(() => { /* 重新读配置 + 重渲染 */ }) } catch { /* ignore */ }
      return () => { try { unsub() } catch { /* ignore */ } }
    })
  }

  // Slot 注册：settings 面板卡片
  ctx.slots.inject('settings.plugin.item', () =>
    ctx.slots.register(
      { name: 'settings.plugin.item', key: PLUGIN_NS, order: 100, inject: () => ({}) },
      MySettingsCard,
    ),
  )
}
```

---

## 十、验证清单

部署前逐项检查：

- [ ] Host 半使用 `ctx.inject(['settings'], ...)` + `installSection`/`register` 双 API 回退
- [ ] Host 半不使用 `import { ... } from '@deepseek-ai/dsh-settings'`
- [ ] 命名空间使用字符串字面量 `'myplugin'`，不经过 `settingsNamespace()`
- [ ] 功能默认值已评估与 0.1.2+ 原生功能的冲突，冲突项设为 `false`
- [ ] 所有 DOM 操作基于 `data-*` 语义属性，不依赖编译期 hash 类名
- [ ] 所有副作用通过 `ctx.effect` 登记，支持清理
- [ ] CSS 变量全部使用 `--dsw-alias-*` 语义 token
- [ ] 卸载时清理所有临时 CSS 变量（`style.removeProperty`）
- [ ] 在 DSH 0.1.1-rc.x 和 0.1.2-rc.1 上各验证一次
- [ ] README 顶部版本适配表格已更新（含 settings API 和冲突功能说明）

---

## 十一、v0.1.3+ Settings 命名空间变更

### 11.1 变更内容

v0.1.3-alpha.1 起，`settingsNamespace()` 包装函数被移除，改用字符串字面量：

```typescript
// ❌ 旧写法（0.1.0-rc.7 ~ 0.1.2-rc.1）
import { settingsNamespace } from '@deepseek-ai/dsh-settings'
export const MY_NS = settingsNamespace('myplugin')

// ✅ 新写法（0.1.3+）
export const MY_NS = 'myplugin' as const
```

### 11.2 兼容性处理

```typescript
// 跨版本兼容：优先字符串，回退 settingsNamespace
export const MY_NS: string = (() => {
  // 0.1.3+ 直接用字符串
  return 'myplugin'
})()
```

实际上，字符串字面量在所有版本中都能工作（浏览器端读取时只看 namespace 字符串），所以**直接迁移到字符串方式即可**。

---

## 十二、v0.1.3+ Permission Presets

### 12.1 变更内容

v0.1.3 新增 `dsh-permission-presets` 统一服务，替代分离的 sandbox + approval 控制：

```typescript
// ❌ 旧方式（0.1.2 及更早）
setSandboxMode(session, 'workspace-write')
setApprovalPolicy(session, 'ask')

// ✅ 新方式（0.1.3+）
ctx.permissionPresets.set(session, 'workspace-write')
```

### 12.2 对插件的影响

- 如果你的插件直接调用 `setSandboxMode`/`setApprovalPolicy`，需要适配
- 如果你的插件不涉及权限控制，无需变更
- 内置预设：`workspace-write`（写+审批）和 `danger-full-access`（无审批）

---

## 十三、v0.1.5+ Session V3 与 Sidebar 重写

### 13.1 Session V3 — surface node 架构

v0.1.5 将 Session 格式从 V2 升级到 V3：

| 维度 | V2 (0.1.2/0.1.3) | V3 (0.1.5) |
|------|-------------------|-----------|
| 系统提示词 | 普通消息 | `surface node zero` |
| 格式 | projection-based | surface node + surface op |
| Inbox | `InboxService` 独立服务 | agent-loop 内部投影 |
| 压缩方式 | shadowed range | surface node 替换 |

**插件影响**：
- 如果你的插件读取 session 数据，需适配 V3 格式（内置自动迁移）
- 如果使用 `ctx.inbox`，需改为订阅 agent-loop 投影
- 如果依赖系统提示词消息语义，需适配 surface node zero
- 🔴 **如果插件向会话写入自定义 message source kind，v2→v3 迁移会直接拒载旧会话**（[#6311](https://github.com/deepseek-ai/deepseek-harness/discussions/6311)）；写入 null turn/step 的 marker 会永久破坏 `/compact`（[#5920](https://github.com/deepseek-ai/deepseek-harness/discussions/5920)）。规避方式与完整陷阱清单见 [upgrade-pitfalls.md](upgrade-pitfalls.md) §一

### 13.2 Sidebar 完全重写

v0.1.5 的 Sidebar 引入了 dockkit 停靠引擎和 5 个 slot：

```typescript
'sidebar.brand.mark'         → single   // 品牌标志
'sidebar.brand.name'         → single   // 品牌名称
'sidebar.workspaces'         → single   // 工作区浏览器
'sidebar.settings'           → single   // 设置入口
'sidebar.footer.action'      → list     // 页脚操作
```

**插件影响**：
- 旧的 Sidebar 插件可能需要重新适配 slot 契约
- 新增 `ui-dockkit`、`ui-sidebar-files`、`ui-sidebar-right`、`ui-sidebar-textpreview` 包
- 消息轨（TurnNavigator）硬编码在 ChatView 中，**无 slot 暴露**

---

## 十四、v0.1.5+ Token Meter API 扩展

### 14.1 变更内容

`ctx.tokenMeter` 从 **3 方法扩展到 7 方法**，新增 `measure()` 等 4 个方法：

| 方法 | 0.1.0-rc.5 | 0.1.5-rc.2 |
|------|-----------|-----------|
| `estimateMessage(message)` | ✅ | ✅ |
| `measure(session, requestHeader?)` | — | 🆕 |
| `estimateContentBlock(block)` | — | 🆕 |
| `estimateToolResult(result)` | — | 🆕 |

> **破坏性**：**无**。旧方法保留，新方法有默认实现。

### 14.2 `TokenMeasurement` 类型

```typescript
interface TokenMeasurement {
  readonly logRevision: SessionLogOffset
  readonly baseline: TokenMeasurementBaseline
  readonly surfaceDeltaTokens: number
  readonly totalTokens: number
  readonly surfaceTokens: number
  readonly nodes: readonly TokenSurfaceNode[]
}
```

### 14.3 迁移路径

```typescript
// ✅ 如果你只需要精确 token 计量 — 使用 measure()
const measurement = ctx.tokenMeter.measure(session)
const cost = calculateCost(measurement.surfaceTokens, measurement.baseline)

// ✅ 如果你需要检测 surface 变化（缓存失效）
const delta = currMeasurement.surfaceDeltaTokens
if (Math.abs(delta) > threshold) { /* cache invalidated */ }

// 旧写法仍可用
const oldEstimate = ctx.tokenMeter.estimateMessage(message) // ✅ 保留
```

---

## 十五、v0.1.5+ LLM Adapter 扩展

### 15.1 变更内容

`LlmAdapter` 从 3 方法扩展到 **7 方法**：

| 方法 | 0.1.0-rc.5 | 0.1.5-rc.2 | 说明 |
|------|-----------|-----------|------|
| `stream()` | ✅ | ✅ | 保留 |
| `resolveModel()` | ✅ | ✅ | 保留 |
| `listModels()` | ✅ | ✅ | 保留 |
| `providerInfo()` | — | 🆕 | 提供商品牌信息 |
| `providerRetryPolicy()` | — | 🆕 | 提供商级重试策略 |
| `imageRequestPricing()` | — | 🆕 | 图像计费信息 |
| `prepareCall()` | — | 🆕 | **HMR 安全隔离** |

> **破坏性**：**无**。新增方法都有默认实现，现有适配器无需立即实现。

### 15.2 `prepareCall()` — HMR 安全

将模型解析与流式分发绑定到同一注册世代，防止 HMR 期间的错配：

```typescript
// v0.1.5 — 推荐实现
async prepareCall(provider: string, model: string, signal?: AbortSignal) {
  const generation = this.currentGeneration
  const modelConfig = await this.resolveModelInternal(provider, model)
  
  return {
    readonly adapter: this,
    readonly modelConfig,
    execute(signal: AbortSignal) {
      if (this.currentGeneration !== generation) {
        throw new Error('HMR safety: adapter generation changed')
      }
      return this.streamInternal({ ...modelConfig, signal })
    }
  }
}
```

### 15.3 `ReplayEnvelope` 结构化

```typescript
// v0.1.0-rc.5
interface AssistantProvenance { replayState: unknown }

// v0.1.5-rc.2
interface ReplayEnvelope {
  response: unknown       // 响应级适配器私有元数据
  blocks?: readonly unknown[]  // 逐块元数据（与发出的块数对齐）
}
```

---

## 十六、v0.1.5+ 子代理目录与模型路由

### 16.1 新增能力

| 能力 | 说明 |
|------|------|
| 子代理目录 | 子代理创建时追加 `subagent/catalog` 事件，投影为可枚举列表 |
| 模型路由 | 每个子代理可独立指定 `provider`/`model`/`reasoningEffort` |
| 路由预检 | 子代理启动前预检 LLM 路由可用性 |

### 16.2 使用示例

```typescript
// 枚举子代理
const children = listChildren(parentAgent)
for (const child of children) {
  console.log(`${child.childId}: ${child.mode} — ${child.status}`)
}

// 子代理模型路由
const result = await startWorkflow({
  agentOptions: {
    provider: 'deepseek-official',
    model: 'deepseek-v3',
    reasoningEffort: 'max'
  }
})
```

---

## 十六A、插件 RPC/HTTP 通道实操(0.1.1 ~ 0.1.5)⚠️

> 2026-09-13 增补,来自 dsh-prime-memory 三轮实测 + better-sidebar main 已验证实现 + 0.1.5-rc.2 源码核读。
> 本节取代 v0.1.5-migration.md / dsh-version-migration-guide.md 中"迁到 `connection.rpc.intercept`"的旧路线。

### 16A.1 三条通道的源码级真相

| 通道 | 0.1.1-rc.2 | 0.1.2-rc.1 | 0.1.5-rc.2 | 结论 |
|------|-----------|-----------|-----------|------|
| `connection.rpc.handle('/channel')` | ✅ 可用 | ✅ 可用 | ❌ **注册成功但请求 405**(#6337) | 不能用于 0.1.5 |
| `connection.rpc.intercept('/api', matches, handler)` | ✅(带 fallback 链) | ✅ **单槽** | ✅ **单槽** | 单槽 = 他插件先注册则你抛错 |
| `ctx.webServer.register(prefix 路由)` | ✅ | ✅ | ✅ **按路径 key 多插件共存** | **推荐,全版本可用** |

关键细节(源码实锤):
- `intercept` 的 channel **只接受 `'/api'`**,传其他值抛 `invalid shared RPC channel`;
- interceptor 单槽:第二个注册者抛 `already has an interceptor`,且失败常被 try/catch 吞成静默回退;
- `handle` 的第三参 options 在 0.1.2-rc.1 已不存在(0.1.1-rc.2 有);
- `/api` 共享通道的请求**先过精确路由(fetchRoutes)再过 interceptor**——精确路由按路径 key 存 Map,可多插件共存;
- 0.1.5 起 webServer 授权按**调用方 fiber** 校验:插件入口必须 `inject = [..., 'connection', 'webServer']`,否则宿主 `fatal load failure`(见 upgrade-pitfalls §2.2)。

### 16A.2 推荐方案:自持 webServer 路由(0.1.1 ~ 0.1.5 全兼容)

Host 半(`src/index.ts`):

```ts
// 0.1.5 按调用方 fiber 校验 webServer 授权,必须声明
export const inject = ['llm', 'tools', 'systemPrompt', 'connection', 'webServer']

export function apply(ctx: Context, config: Config) {
  ctx.effect(() => ctx.webServer.register({
    kind: 'prefix',
    path: '/your-plugin/api',
    handler: async (req, res) => {
      // ① loopback fence(DNS-rebinding 防护;connection 不导出实现,可抄 better-sidebar src/trust-fence.ts)
      if (!fence(req)) return writeJson(res, 403, { ok: false, error: { code: 'forbidden', message: 'forbidden' } })
      // ② method 校验(自有 405 语义,别依赖分发层)
      if (req.method !== 'POST') return writeJson(res, 405, { ok: false, error: { code: 'method-error', message: 'method not allowed' } })
      // ③ 路径取方法名 → 分发 → 自有信封 {ok,value}|{ok,error}
      const method = pathname.slice('/your-plugin/api/'.length)
      writeJson(res, 200, await dispatch(method, await readJsonBody(req)))
    },
  }), 'your-plugin: api routes')
}
```

Client 半(不依赖 connection 服务,原生 fetch):

```ts
const res = await fetch(`/your-plugin/api/${method}`, {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify(payload),
})
if (!res.ok) throw new Error(`transport failure: HTTP ${res.status}`)
return await res.json()   // {ok,value}|{ok,error}
```

要点:
- **信封自有**,不要照抄 connection 的 client-request/server-response 信封(那是 intercept/handle 通道的协议,自持路由没必要);
- **fence 只做 DNS-rebinding 防护**(Host 须 loopback),不做用户鉴权;面板类数据可接受,机密字段在响应前必须脱敏;
- webServer 服务可能晚于插件就绪:探测 + `internal/service` 迁移监听重挂(模式同 settings 注册);
- 注册外面包 try/catch,把授权模型再变化降级为"面板不可用"而非宿主崩溃。

### 16A.3 兼容旧版(0.1.1/0.1.2)的回退顺序

必须在 0.1.1/0.1.2 上同时工作的插件,host 半按序回退:

1. `connection.fetch.register` 精确路由(若存在)——0.1.5 上也能用且不占 interceptor 槽;
2. `connection.rpc.intercept('/api', matches, handler)`——0.1.1-rc.2 起存在,但 0.1.2+ 单槽;
3. `connection.rpc.handle('/channel', handler)`——0.1.1/0.1.2 可用,0.1.5 上 405(仅兜旧)。

client 半按 `['/api', '/自定义通道']` 顺序重试并记忆成功通道(信封内业务错误 ok:false 不触发重试,只有传输层 throw 才换通道)。

### 16A.4 客户端声明式注入纪律（区分常备服务与可选服务）

```ts
// ❌ 错误:connection 是可选服务,部分宿主缺席/晚到 → apply 永久等待,UI 全静默消失、零报错
export const inject = ['slots', 'connection']

// ✅ 正确:shell 常备服务声明式注入(官方模式,0.1.5-rc.2 实测正常);可选服务懒取降级
export const inject = ['slots', 'locale', 'settingsScope']   // 设置 UI 必需的常备服务
export function apply(ctx) {
  const conn = ctx.get('connection')   // 可选服务:可能 undefined,功能级降级
  console.info('[your-plugin] client apply')   // 诊断点:UI 不显示时先看这行
}
```

**⚠️ 两个方向都会翻车，别矫枉过正**（2026-09-17 实测校准）：

- 把**常备服务**（`slots`/`locale`/`settingsScope`）也改成 apply 内 `ctx.get()` 懒取 → 激活竞态：settings 客户端晚于本插件激活时 `ctx.get` 返回 undefined，早退后**全部设置入口静默消失**（dsh-context-compression-improved 0.1.0 实录）。常备服务不存在"缺席"的合法状态——它们由设置 shell 提供，声明式等待即可；
- 把**可选服务**写进声明式 inject → 缺席宿主上 apply 永久挂起，同样全静默。

判别标准：缺席是否为合法状态。是 → 懒取降级；否 → 声明式。席位注册无论哪种都配 seat-pin 契约测试（[settings-seat-pinning.md](settings-seat-pinning.md)）。

判别口诀:**UI 不渲染且 Console 无 apply 日志 = 加载/注入层问题(声明式 inject 等待未提供服务,查 inject 清单;或懒取早退,查 warn);有日志但没渲染 = slot 注册层问题**(如 0.1.2+ 设置卡片注册到 `settings.plugin.item`(keyed 命名空间)或 `settings.plugins.tab`/`settings.section`——**单席位**,双注册在 0.1.5 上是重复渲染而非互补回退)。

### 16A.5 其他易误判点

- `package.json` 的 `dsh.client.inject` 清单写了不存在的包名**不会**导致加载失败(宿主 `arriveGraphRow` 对不存在的依赖静默跳过)——按 bundle 实际 require 的包声明即可;
- slot 注册失败(未声明槽/单槽被占)会在**插件激活期抛错**,所以每个 `slots.inject/register` 独立 try/catch,防止一处失败拖垮全部注册;
- fiber 重启(fiber 重挂/HMR)后 webServer/settings 注册的"already registered"类错误:进程内缓存 scope + 服务实例判活(`internal/service` 事件携带新实例)重挂,参考 compatibility-guide §2 的 settings 模式同款思路。

## 十七、深度文档索引

v0.1.5 的每个变更维度都有更深入的文档，供需要详细了解技术细节的开发者参考：

| 主题 | 插件框架总览 | 源码分析（技术细节） |
|------|-------------|---------------------|
| **Token Meter** | 本章（第十四章） | [Token Meter 深度指南](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md#一token-meter-api-深度分析) |
| **Permission Presets** | 本章（第三章 + 第十五章） | [Permission Presets 深度指南](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md#二permission-presets-深度分析) |
| **Inbox 投影** | 本章（第四章） | [Inbox 投影深度指南](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md#三inbox-投影重构深度分析) |
| **LLM Adapter** | 本章（第十五章） | [LLM Adapter 深度指南](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md#四llm-adapter-深度分析) |
| **Sidebar Slot** | 本章（第十三章） | [Sidebar Slot 深度指南](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md#五sidebar-slot-深度分析) |
| **Session V3** | 本章（第十三章） | [Session V3 深度指南](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md#六session-v3-深度分析) |
| **子代理目录** | 本章（第十六章） | [子代理目录深度指南](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md#七子代理目录深度分析) |

> **推荐阅读顺序**：插件框架总览 → [v0.1.5-migration.md](v0.1.5-migration.md)（引导性指南）→ [plugin-migration-guide.md](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md)（技术细节）

---

## 十八、宿主工作区存储的只读观察与插件数据生命周期清理

> 来源：dsh-perm-gate session sweep 专项（2026-09-14，main/legacy/compat 三线实证）。
> 解决的问题：插件按 session 落盘的数据（审计事件、快照、缓存），在宿主侧 session 被归档或删除后成为永久孤儿。

### 18.1 workspace.json 的结构事实（DSH 宿主自有存储，实测 v2 格式）

路径 `~/.dsh/storages/workspace.json`（`$DSH_HOME/storages/workspace.json`）：

```jsonc
{
  "unit": { "name": "workspace", "version": 2 },
  "global": {
    "workspaceIds": ["<uuid>"],
    "archivedSessionIds": ["session-<uuid>"]      // 已归档 session
  },
  "tables": {
    "workspaces": {
      "<uuid>": {
        "path": "E:\...", "title": "...",
        "sessionIds": ["session-<uuid>"],          // 该工作区的活跃 session
        "createdAt": "...", "updatedAt": "..."
      }
    }
  }
}
```

**归类规则**：活跃 = 所有 `tables.workspaces[*].sessionIds` 的并集；归档 = `global.archivedSessionIds`；**不存在 = 两者皆无**（session 被彻底删除，无法从该文件枚举，只能以"插件侧持有的 sessionId ∉ 活跃且 ∉ 归档"反推）。所有 id 带 `session-` 前缀，跨源比较前统一剥除。

### 18.2 观察模式的三条铁律

1. **只读**。该文件由宿主高频重写（mtime 持续变化），插件绝不写入；`JSON.parse` 失败（撕裂读）= 本轮跳过，下轮重扫，fail-open、不重试不阻塞。
2. **不可归属的数据永不删**。`sessionId` 为空、行/文件解析失败的数据一律保留（dsh-perm-gate 的 `snapshotMatchesSession` 早已确立同一语义：无 sessionId 的 legacy 快照永不匹配过滤）。
3. **fail-open 收尾**。任何 I/O 错误只 `console.warn` 一行、放弃本轮；清理是 best-effort，永远不能影响门控/功能主路径。

### 18.3 清理实现要点（JSONL + 目录快照的通用做法）

```typescript
// events.jsonl：读全量 → 过滤 → 仅当确有删除时原子替换
const tmp = `${eventsFile}.sweep-tmp`
writeFileSync(tmp, kept.join('
') + '
', 'utf8')
renameSync(tmp, eventsFile)   // 同步 I/O：与插件自身的 appendFileSync 同进程单线程，无交错窗口

// snapshots/<eventId>.json：逐文件读内嵌 sessionId 判定后 rmSync
```

适用判断：先分清哪些插件数据是"按 session 归属"（审计流、快照、会话级缓存），哪些是跨 session 共享的（如按 `tool|category` 键学习的数据——不随 session 清理），后者清了会让功能回退（如回到"每次都问"）。

### 18.4 插件后台定时任务模式

```typescript
if (config.sessionSweep !== false) {          // 功能开关：false 时连定时器都不创建
  const sweepOnce = (): void => { /* fail-open 清理 */ }
  const first = setTimeout(sweepOnce, 0)      // 启动首扫：不拖慢 apply()
  const hourly = setInterval(sweepOnce, 60 * 60 * 1000)
  hourly.unref?.()                            // 不阻止宿主进程退出
  ctx.effect(() => () => {
    clearTimeout(first)
    clearInterval(hourly)                     // 插件卸载/重载不泄漏
  }, 'my-plugin: session sweep')
}
```

三条缺一不可：`unref`（定时器不钉住进程）、`ctx.effect` 注销（重载不叠加定时器）、开关关闭时零定时器（可用测试钉住："关闭后数据不被清理且 dispose 不抛"）。

---

## 十九、apply() 的最小 mock 集成测试配方

> 脱离宿主端到端验证 apply() 接线（定时器、路由注册、disposer），无需启动 DSH。
> 完整范例：dsh-perm-gate `test/session-sweep-apply.spec.ts`（main/legacy/compat 三线同款）。

apply() 的 ctx 消费面通常只有四个方法，最小 mock 即可覆盖：

```typescript
function mockCtx() {
  const disposers: Array<() => void> = []
  return {
    ctx: {
      effect(fn: () => () => void): void { disposers.push(fn()) },
      get(): undefined { return undefined },                     // 服务探测走 fallback
      inject(_deps: readonly string[], _fn: (a: never) => void): void {
        // 不回调 = 模拟 settings/approval 等 host 服务缺席 → 插件自动 stand down
      },
      on(_name: string, _listener: (...args: never[]) => unknown): void {},
    },
    dispose: () => disposers.forEach((d) => d()),
  }
}

// 三段式：写夹具 → apply() → await 让 setTimeout(0) 首扫落地 → 断言
const { ctx, dispose } = mockCtx()
apply(ctx as never, { dshHome: dir, workspaceStoreFile: store } as never)
await new Promise((r) => setTimeout(r, 20))    // 让启动首扫这类 setTimeout(0) 任务跑完
// ...断言夹具数据被清理、活跃数据原样
expect(() => dispose()).not.toThrow()          // 注销路径不抛
```

注意：`inject` **不回调**（而非回调时传 undefined）才是"服务缺席"的正确模拟——插件的 `ctx.inject(['settings'], cb)` 在服务不存在时本就不执行 cb；强行回调反而会触发插件内部不一致路径。测试夹具一律 `mkdtempSync(tmpdir())`，绝不指向真机 `~/.dsh` 数据。

---

## 附录：版本兼容性速查

```
DSH 版本                          settings API                      客户端包              Session    关键变化
─────────────────────────────────────────────────────────────────────────────────────────────────────────────
0.1.0-rc.7 ~ 0.1.1-rc.x          register ✅                        dsh-client-runtime    V1        基础架构
0.1.2-alpha.2+ / 0.1.2-rc.1      installSection ✅                  dsh-client-store      V2        大重构
0.1.3-alpha.1+                    字符串命名空间                      dsh-client-store      V2+       Permission Presets
0.1.5-alpha.1+                    字符串命名空间                      dsh-client-store      V3        Sidebar 重写 + Electron
0.1.6-alpha.1                     installSection ✅（未变）           dsh-client-store      V3        四能力族 + 公共 manifest + 解析代际
0.1.7-rc.1                       configure ✅ / installSection ❌    dsh-client-store      **V4**    设置换代 + peer 强制 + 席位收窄
0.2.0-rc.1                        configure ✅（未变）               dsh-client-store      V4        世代门槛 + Schedule opt-in + 遥测收口
```

> **0.1.7 一行的三个「不计入兼容期」提醒**：`installSection` **已删除**（无垫片）；`settings.plugin.item` 席位**已移除**；`$DSH_HOME/settings.yaml` **已移除**。三项都属"不改就静默失效"类型，详见 §二十一。

> **0.2.0 一行的两条提醒**：**peer 世代门槛**——`>=0.1.7-rc.1 <0.2.0-0` 的插件在 `0.2.0-rc.1` 宿主上**安装被拒**（semver 中数值型预发布标识 `0.2.0-0` **小于**字母型的 `0.2.0-rc.1`，故 `0.2.0-rc.1` 不满足 `<0.2.0-0`）；**Schedule 默认组合移除**——`time-context`/`schedule`/`ui-schedule` 三行从 web-app bundle 整行删除，转 optional bundle opt-in。settings API / manifest 契约 / 会话格式 V4 / 加载器 / HMR / slot 机制**全部未变**，详见 §二十二。

> **参考**：`dsh-tidychat` v0.2.6 → v0.2.7 实际适配提交：
> - 折叠重做：`652a1f1`（model-retry 处理）
> - v0.2.6：`22620d8`（折叠/分隔线重做 + 定位条暂缓）
> - v0.2.7：`19c6a2d`（settings API 向后兼容）
> - README 适配矩阵：`ea43d88`

## 二十、v0.1.5 客户端与运行时 API 变更速查（实测实证）

> 来源：dsh-context-compression-improved compat/0.1.5 分支适配实测（2026-09-14）。逐条均在本机复现并有对应修复。与 upgrade-pitfalls.md §七 配合阅读。

### 12.1 客户端包迁移（0.1.2 起的破坏性重构，0.1.5 收尾）

- `@deepseek-ai/dsh-client-runtime` 已删除（npm 止步 0.1.1-rc.2），客户端栈为 `dsh-client-store`。inject 列表、peerDependencies、`import ... from '.../client'` 三处都要迁。
- **类型来源全部换位**：
  - `ClientContext` → `import type { Context as ClientContext } from '@deepseek-ai/cordis'`（0.1.5 各 client 包内部就是这么定义的）。
  - `SettingsScope` / `SettingsScopeSnapshot` → `@deepseek-ai/dsh-client-ui-settings/client`。
  - 会话 hooks（`useSessions` 等）不再由 runtime 提供：`@deepseek-ai/dsh-client-ui-session/client` 通过 `declare module '@deepseek-ai/dsh-client-ui-slots'` 合并进 `GlobalStandardProps`——**必须 type-only 引入该包**增强才生效，且 inject 清单要加 `dsh-client-ui-session`。
- **`ctx.slots` 不再有公开类型包**（原 dsh-client-runtime 挂载）：runtime 仍在，按官方 dsh-plugin-template 的方式自行声明模块扩充（`interface Context { slots: SlotsService }`，register 用 `Pick<SlotCore, 'register'>` 保住重载检查，`inject(slot, register)` 手写）。

### 12.2 客户端行为降级：`agentPreset` 不再暴露给浏览器

- 0.1.5 的 `SessionSummary` 浏览器摘要不再携带 `agentPreset`（`SessionWireHeader` 有但不下发），客户端无法判断当前会话是否 Minimal preset。
- 依赖它做 UI 门控的插件只能降级：选择器保持可选 + CHANGELOG 记录。不要试图从 projection 里找——`SessionProjectionMap` 里没有 preset。

### 12.3 运行时 API 变更（0.1.1-rc.2 → 0.1.5-rc.2 实测清单）

| 变更 | 旧 → 新 | 破坏性 |
|---|---|---|
| surface 替换操作 | `{ op: 'replace', start, end }` → `{ op: 'replace', startSeq, endSeq }`（`SessionSeq()` 品牌化） | 🔴 类型级 |
| `compaction/prune` 数据 | `shadowedRange: { start, end }` 字段名不变，值品牌化 | 🟡 |
| `agentLoop.create()` | 返回 `Promise<Agent>` | 🟡 |
| `session.events` | 移除，用 `snapshotEvents()` | 🟡（已有双路径层则免） |
| `dsh-llm` 的 `CallId` | 改名 `ToolCallId` | 🟡 |
| `settingsNamespace()` | 删除，命名空间为运行时校验的普通字符串 | 🟡 |
| SystemPrompt 配置 | `persona` → `personaPrefix` | 🟡 |
| AgentPresets 配置 | `includeShippedRoot` 成为必填 boolean | 🟡 |
| cordis 插件启动 | `await ctx.plugin(X)` 不再等待就绪，必须 `.await()` | 🔴（见 pitfalls §7.1） |
| firehose 覆盖 | seed-reopen 事件不进 `session/event`（Native auto-compact 即此路径） | 🔴（见 pitfalls §7.2） |
| `session.firstLiveSeq` | 替代 `header.seedLength`（数值型，0 = 无 seed） | 🟢 |
| peer 范围写法 | 必须 `>=0.1.5-rc.2 <0.2.0-0`（semver 预发布规则，见 pitfalls §7.3） | 🔴 |

### 12.4 e2e / 测试基建适配要点

- mock registry 的官方包清单从根 `devDependencies` 动态生成（覆盖 0.1.5 拆分后的完整 peer 闭包），不要手抄固定列表。
- consumer 临时目录写入独立 `pnpm-workspace.yaml`，阻断祖先工作区吸收（pitfalls §7.5）。
- 测试内插件挂载全部 `.await()`；`mountAgentLoopTestDependencies` 已含 SessionProjectionRegistry，勿重复挂。
- `.gitattributes` 标记字节钉死资产 `-text`，防 autocrlf 损坏 SHA-256 校验（pitfalls §7.4）。

---

## 二十一、v0.1.6 / v0.1.7 兼容性变更速查（源码实证）

> 来源：`deepseek-harness` 检出 `dsh-v0.1.7-rc.1`（`46a7f68b09`）对 `dsh-v0.1.6-alpha.1`（`0a15e36e7f`）与 `dsh-v0.1.5-rc.2`（`fb2c4b9e69`）的实测差异。
> 与 [upgrade-pitfalls.md](upgrade-pitfalls.md) §八、[v0.1.7-migration.md](v0.1.7-migration.md) 配合阅读。

### 21.1 一句话分级

| 级别 | 变更 | 谁必须动手 |
|---|---|---|
| 🔴 | `settings.installSection()` **删除**（0.1.5/0.1.6 各 15 处引用 → 0.1.7 **0 处**） | 所有带设置表单/设置页的插件 |
| 🔴 | `settings.plugin.item` 席位**移除**（13 → 13 → **1**，仅剩一处历史注释） | 注册该席位的插件 |
| 🔴 | `$DSH_HOME/settings.yaml` **移除**（一次性导入为 `settings.yaml.imported`） | 依赖该文件的部署 |
| 🔴 | `@deepseek-ai/dsh*` 的 **peer 范围强制校验**（**不是 `engines.dsh`**） | 声明了 DSH peer 的插件 |
| 🔴 | `dsh.profile.patchReload` **移除** | 手写 profile 清单者 |
| 🔴 | HMR 包改名 `cordis-plugin-hmr` → **`dsh-hmr`** | 在 YAML 引用 HMR 行的组合 |
| 🔴 | 会话格式 **V3 → V4**（不可回退） | 直接读写会话的插件 |
| 🔴 | `agent-team-web-profile` **整包删除**（非改名） | 选择该 bundle 的既有 profile |
| 🟡 | 可热改字段需声明 `Volatile<T>` | 希望设置页出现表单的插件 |
| 🟡 | `DshManifest` 公开面再收窄（3 个内部字段移出） | 引用 `configTrees` / `sessionFormatMigration` / `moduleFallback` 的插件 |
| 🟡 | 客户端模块 rev 改为 mtime/ctime/size | 自建 rev 缓存的插件/工具链 |
| 🟢 | `dsh.bundle.patch` 支持有序文件列表 | 可选 |
| 🟢 | 插件显示元数据 `locale/<lang>.json` 的 `meta` | 可选 |

> **基线遗漏订正（2026-10-01）**：本节实证链以 `dsh-v0.1.6-alpha.1` 为"旧"基线，而**客户端会话导航删除恰好发生在 `alpha.1 → alpha.2` 之间**（`ISessions.open` 与 `SessionListState.current` 同 commit 移除），故未入上表——完整影响面、逐版本源码坐标与迁移写法见 §二十三。

### 21.2 设置：从"独立设置库 + 席位"到"Config 派生"

| 项 | ≤0.1.6 | 0.1.7 |
|---|---|---|
| 席位注册 | `settings.installSection(owner, ns, schema, entry, hooks)` | **`settings.configure(presentation, owner)`**（`:266`） |
| 重复注册 | 未定义 | **抛错** `Settings presentation is already configured for this plugin instance`（`:268`） |
| 命名空间 | `SettingsNamespace` 字符串 | **无概念**，按 profile entry id 识别 |
| 热改字段 | 独立 settings schema | **Config `.volatile()`**（0.1.6 时该 API 完全不存在） |
| 权威存储 | `$DSH_HOME/settings.yaml` | 活动 profile 的 `cordis.patch.yml` |
| 跨 profile 共享 | 支持 | **不支持** |

标准写法（官方各包一致）：

```ts
ctx.inject(['settings'], (child) => {
  child.effect(() => child.settings.configure({ auto: false }, ctx.fiber))
})
```

客户端读写配置的新 API 是 **`ctx.configForms`**（0.1.7 全新，实测 0 → 0 → **67** 个文件引用）：`ctx.configForms.get(entryId)` 取可接受值与共享写队列；`ctx.configForms.describe()` 做跨命名空间读取。提交时带上编辑前读到的 revision；冲突保留草稿。

### 21.3 席位存活表（0.1.7 现行）

| 席位 | 0.1.5/0.1.6 | 0.1.7 |
|---|---|---|
| `settings.plugin.item` | 13 | **1（仅历史注释）→ 已移除** |
| `settings.plugins.tab` | 9 | **8 → 仍在** |
| `settings.section` | 21 | **21 → 仍在** |
| `settings.onboarding` | 14 | 14 → 仍在 |
| `settings.models.provider-card` | 8 | 8 → 仍在 |

声明权威位置：`packages/client/ui-settings/src/client/contract/slots.ts`（`settings.section` 在 `:57`、`settings.plugins.tab` 在 `:66`）。详见 [settings-seat-pinning.md](settings-seat-pinning.md)。

### 21.4 peer 范围强制校验（**≤0.2.1-alpha.3 时代：不是 `engines.dsh`**；≥0.2.1-alpha.4 判据已换代，见 §25.2）

`apps/cli/README.md`（区间新增）：安装期与 profile 启动期都会校验声明的 DSH peer 范围，比对 `dsh --version` 所示运行时。

**但校验对象是 `peerDependencies`**（`packages/boot/app-boot/src/plugin-compatibility.ts:68-87`）：

- `:68` 无 `peerDependencies` 字段 → 直接判定兼容；
- `:75` 只取 `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*`；
- `:76` `workspace:^` / `:~` / `:*` 视为当前运行时版本；
- `:77` `semver.satisfies(..., { includePrerelease: true })`；
- `:84-87` 豁免键 `name@version` → 精确运行时版本数组。

**官方原文直证 `engines.dsh` 不参与**：

- `packages/boot/app-boot/README.md:52`：`Before a profile imports a plugin, DSH checks its peerDependencies on @deepseek-ai/dsh and @deepseek-ai/dsh-*…`
- `packages/util/package-manifest/README.md:93`：`Compatibility is declarative. Current installers and loaders do not enforce dsh.manifestVersion or engines.dsh…`

拒绝形态：错误码 **`incompatible-version`**，逐包给 `name`/`version`/`runtimeVersion`/未满足 `peers`；CLI 会打印确切的 `allow-version` 命令。豁免三命令：`version-exemptions` / `allow-version <pkg@ver> --dsh-version <runtime> --accept-risk` / `revoke-version <pkg@ver> --dsh-version <runtime>`（授予前打印风险警告）。

> `:77` 的 `includePrerelease: true` 意味着该校验**接纳预发布**，`>=0.1.5-rc.2 <0.2.0` 在此路径下**能**匹配 `0.1.7-rc.1`。但 pnpm 自身解析未必同样宽松，跨 rc 线仍建议 `-0` 上界（§附录与 pitfalls §7.3）。

### 21.5 清单类型（`packages/util/package-manifest/src/types.ts`）

| 变化 | 内容 |
|---|---|
| `dsh.bundle.patch` | `string` → **`string \| string[]`**（PR #4722；列表按序作为**一个层**应用，各文件相对路径**在该文件旁**解析） |
| `dsh.profile.patchReload` | **删除**（连同 `ProfilePatchReload` 类型） |
| 移出公开类型 | `configTrees` / `sessionFormatMigration` / `moduleFallback` |
| 新增类型 | `DshPackageManifest`、`DshEnginesManifest`、`LocalizedText`、`PluginLocalizedMeta` |
| `icon` 约束 | SVG/PNG/JPEG/WebP，相对清单目录，**≤256 KiB**，realpath 后须仍在目录内 |

### 21.6 客户端模块 rev 语义

| 项 | ≤0.1.6 | 0.1.7 |
|---|---|---|
| 行 rev 派生 | 内容哈希（脚本字节 + source map） | **mtime / ctime / size**，不哈希字节 |
| 跨 Host 重启 | rev 变化 | **保持稳定** |
| source map | 随脚本参与 | **首次 map `GET` 惰性读取并缓存**，map 体由首次 GET 固定 |
| `artifactBaseline` | `path`/`mtimeMs`/`size` | **+ `ctimeMs`** |
| registry 读面 | `graph()`/`clientPath()`/`artifactBaseline()` | **+ `fetchBundle()`** |
| `__ModuleLoader__` | — | **契约无破坏性变化**；其注册的 factory 新增 `chunk?` 与 `require.async` |

### 21.7 会话格式 V3 → V4

`SESSION_FORMAT_VERSION` 3 → 4（`packages/core/session/src/types.ts:89`）。四项语义变更：tool role 结果一等化（必需 `toolCallId`、可选 `isError`，`tool-result` 退出 content-block 联合）；生产者自有 source 取代插件包装器；新增 `developer/message` 事件；`turn/end.reason` 新增 `forked`。迁移包 `packages/session/session-format-v3-to-v4/` 本版新增。

**运营要点**：writer 已是 4，但 `docs/session-format-status.md` 的发布记录仍是 **3**（evidenceTag `dsh-v0.1.5-alpha.1`）；官方明确 rc 级发布**即已建立已发布格式义务**。读 open 在内存中迁移、写 open 才发布版本命名后继；**V3 reader 拒绝更新的代际，且不支持降级**。

### 21.8 LLM 与内容模型的连带变更（影响读写消息的插件）

- **DeepSeek 彻底 Messages-only**：`packages/llm/llm-deepseek/src/protocols/` 目录**已不存在**（上版含 `chat-completions/` 5 文件）；源码检索 `chat-completions` 系列 0 命中；`config.ts:215-217` 对传入 `protocol` 键**直接抛错**。因此**用户侧存量 `protocol: chat-completions` 配置会硬失败**，不是静默降级。
- `DEFAULT_MODELS` 从上版 4 个减到 2 个（`deepseek-flash`、`deepseek-v4-pro`）。
- `ContentBlockMap` 的 `'tool-result'` 被 `'tool-addition'` / `'tool-removal'` 取代；`MessageSourceMap` 取消 `plugin` 兜底 kind（改用生产者自有声明合并）。
- `packages/llm/llm/src/content.ts` 与 `token-meter` 同步删除所有 `tool-result` 递归遍历分支。
- 多模态保留改为 token 制：`maxInlineTokens` 默认 **12500**（原 `maxInlineBytes` 50000）。

### 21.9 能力缝增删（`docs/capability-seams.md` 生成区实测）

**本版删除**两条缝边：`svc_settings --> pkg_llm_deepseek` 与 `svc_settings --> pkg_llm_pi_ai`（两个 LLM 适配器不再经 settings 服务）。

**本版新增**：`ctx.officeToPdf`、`ctx.workspaceChanges`、`ctx.speechToText`、`ctx.speechController`、`ctx.pluginManager`、`ctx.pluginRegistryProbe`、`ctx.configEditor`、`ctx.hmr`、`ctx.profileContext`、`ctx.connection`、`ctx.productTelemetry`、`ctx.deepseekAccount`、`ctx.jobController`。

> **注意 `ctx.productTelemetry` 未被任何 shipped profile 挂载**（全树 `cordis.yml` / `cordis.patch.yml` 无引用；`docs/capability-seams.md:606` 的 implementations/consumers/companion 三列全为 `-`）。它与 `session-telemetry-otel`（**确实挂载于 `packages/bundle/base/cordis.patch.yml:204-210`**，默认 `FEEDBACK_ONLY`）不在同一层，不可互相类推。

### 21.10 升级自检命令

```powershell
$repo = 'E:\test\rewrite-agently\deepseek-harness'

# 1) 席位 API 换代（预期 15 / 15 / 0）
foreach ($t in @('dsh-v0.1.5-rc.2','dsh-v0.1.6-alpha.1','dsh-v0.1.7-rc.1')) {
  "$t : " + (git -C $repo grep -c 'installSection' $t -- packages | Measure-Object).Count
}

# 2) .volatile() 是本版新增（预期 0 / 0 / 多处）
foreach ($t in @('dsh-v0.1.5-rc.2','dsh-v0.1.6-alpha.1','dsh-v0.1.7-rc.1')) {
  "$t : " + (git -C $repo grep -c '\.volatile\(' $t -- packages | Measure-Object).Count
}

# 3) 席位存活（预期 plugin.item=1 注释 / plugins.tab=8 / section=21）
foreach ($s in @('settings.plugin.item','settings.plugins.tab','settings.section')) {
  "$s : " + (git -C $repo grep -c $s dsh-v0.1.7-rc.1 -- packages | Measure-Object).Count
}

# 4) peer 校验读什么（应只见 peerDependencies，不见 engines）
git -C $repo show dsh-v0.1.7-rc.1:packages/boot/app-boot/src/plugin-compatibility.ts

# 5) 会话格式（预期 3 / 3 / 4）
foreach ($t in @('dsh-v0.1.5-rc.2','dsh-v0.1.6-alpha.1','dsh-v0.1.7-rc.1')) {
  git -C $repo grep -n 'SESSION_FORMAT_VERSION = ' $t -- packages/core/session/src/types.ts
}
```

> **统计口径提醒**：本机 shell 实为 **Windows PowerShell 5.1**，`Get-Content | Measure-Object -Line` 与 `(Get-Content).Count` 读取**含非 ASCII 的 UTF-8 无 BOM** 文件时会**少算行数**。统计行数请改用 `[System.IO.File]::ReadAllLines($p).Count` 或 `git diff --numstat`。另：在仓库根使用 `Get-ChildItem -Recurse` 会跟进 `vendor/`、`node_modules` 符号链接并超时，应改用 `grep` 工具或限定目录。

## 二十二、v0.2.0-rc.1 兼容性变更速查（源码实证）

> 来源：`deepseek-harness` 检出 `dsh-v0.2.0-rc.1`（`4878cdabd8`）对 `dsh-v0.1.7-rc.2`（`477b4f4205`）的实测差异，261 commits（167 非 merge + 94 merge）。
> 与 [upgrade-pitfalls.md](upgrade-pitfalls.md) §九、[v0.2.0-migration.md](v0.2.0-migration.md) 配合阅读。
> **总结论：无 API 层硬 breaking change**——manifest（`packages/util/package-manifest/src/types.ts` 区间 diff 为空）、settings API、加载器 / HMR / slot 机制、会话格式 V4 全部未动。需要动手的只有 peer 范围与两处语义复核。

| 级别 | 变更 | 影响面 | 证据 |
|---|---|---|---|
| 🔴 | **peer 世代门槛**：`>=0.1.7-rc.1 <0.2.0-0` 在 `0.2.0-rc.1` 宿主不满足，**安装被拒**（preflight 拒绝 + 安装后复查回滚 + 启动拒绝加载），精确版本豁免除外 | 所有 0.1.7 线插件 | `packages/boot/app-boot/src/plugin-compatibility.ts:61`（`includePrerelease` semver）；`packages/boot/plugin-manager/src/operations.ts:323,475` |
| 🟡 | **Schedule 默认组合移除**：`time-context`/`schedule`/`ui-schedule` 从 web-app bundle 整行删除，迁 optional bundle `@deepseek-ai/dsh-experimental-schedule-bundle`；引用这三个 id 的 patch 报 `patch: entry <id> not found` | 依赖 `schedule_*` 工具或 patch 这三个 id 的插件 | `packages/bundle/web-app/cordis.patch.yml`；`packages/boot/app-boot/src/profile.ts:213`（`OPTIONAL_BUNDLES`） |
| 🟡 | **`displayTitle` 空串语义**：`SessionRowOwnerProps.displayTitle` / `SessionNode.title` 不再兜底 project basename / Session id，可能为空串；渲染层 `node.title \|\| t('session.untitled')` 兜底 | Session 行动作 slot 消费者 | `packages/client/ui-workspace/src/client/contract/slots.ts:79`、`tree.ts sessionTitle()`、`Rows.tsx` |
| 🟢 | `forkSession(sessionId)` → `(sessionId, onCreated?) => Promise<SessionId>`（调用者兼容，实现者适配） | override 该接口的插件 | `ui-workspace/src/client/navigation.ts:45-53`；`session-controller/src/client/contract/sessions.ts` |
| 🟢 | composer 提交契约扩展：`SessionInput.submit(mode?, source?)`、`SubmitAttempt`/`InputEvent` 可选 `submission` 字段、新增 `MessageSubmission` 类型 | 实现 composer 契约的插件 | `ui-conversation/src/client/contract/composer-submission.ts`、`input.ts:189,283-298` |
| 🟢 | `TextShimmer` DOM 重构（嵌套包装 + `data-shimmer-decoration`） | 覆盖其样式/DOM 的插件 UI | `ui-primitives/src/TextShimmer.tsx` + `.module.css`（`ae9a455bfd`） |
| 🟢 | `session-log-deepseek.Config.enabled` 改 `Volatile<boolean>` 且由可选变必有；用户改开关即刻生效（免重启） | 直接读该 Config 类型的代码 | `packages/session/session-log-deepseek/src/index.ts`；新 UI 包 `dsh-client-ui-settings-session-log`（General 设置 order 90） |
| ⚪ | 新服务 `ctx.otel`（`createEventReporter` / `createSessionLogReporter`，字节限额 `maxRequestBytes` ≤ 4,000,000）与 `ctx.productAnalytics`（仅 desktop profile 挂载）；均为可选注入 | 想接遥测/埋点的插件（可选采用） | `packages/telemetry/otel/`；`packages/client/product-analytics/`；`packages/bundle/base/cordis.patch.yml`、`web-app/cordis.patch.yml` |
| ⚪ | OTLP 端点迁移：`harness-telemetry.deepseeksvc.com` → `dsh-otel-collector.deepseeksvc.com`（未设 `DSH_TELEMETRY_OTLP_URL` 的安装改发新 collector） | 自建遥测消费方（运维） | `packages/bundle/base/cordis.patch.yml` |
| ⚪ | Web 默认组合不再携带 Schedule 的 4 个 tool schema 与逐步 durable clock 消息（prompt 减负）；`transcriptView` 非 Desktop Web 默认 `detailed`（Desktop 仍 `standard`） | 全体插件（间接利好） | `packages/bundle/web-app/cordis.patch.yml`；`ui-chat/src/chat-settings.ts:32`、`client/apply.ts:149` |

### 22.1 peer 范围迁移动作（唯一必做项）

```jsonc
// package.json —— peerDependencies
// 旧（0.1.7 线）
"@deepseek-ai/dsh": ">=0.1.7-rc.1 <0.2.0-0"
// 新（0.2.0 线）
"@deepseek-ai/dsh": ">=0.2.0-rc.1 <0.3.0-0"
// 或跨线（0.2.0-rc.1 对 0.1.7 插件 API 完全兼容时可选，自行承担跨线测试义务）
"@deepseek-ai/dsh": ">=0.1.7-rc.1 <0.3.0-0"
```

### 22.2 可复核命令

```bash
repo=E:/test/rewrite-agently/deepseek-harness

# peer 校验语义（应见 includePrerelease）
git -C $repo grep -n "includePrerelease" dsh-v0.2.0-rc.1 -- packages/boot/app-boot/src/plugin-compatibility.ts

# manifest 契约未动（diff 应为空）
git -C $repo diff dsh-v0.1.7-rc.2..dsh-v0.2.0-rc.1 -- packages/util/package-manifest/src/types.ts

# Schedule bundle 化（web-app patch 应删除三行）
git -C $repo diff dsh-v0.1.7-rc.2..dsh-v0.2.0-rc.1 -- packages/bundle/web-app/cordis.patch.yml

# displayTitle 语义
git -C $repo diff dsh-v0.1.7-rc.2..dsh-v0.2.0-rc.1 -- packages/client/ui-workspace/src/client/contract/slots.ts

# 会话格式（预期 4）
git -C $repo grep -n "currentVersion" dsh-v0.2.0-rc.1 -- packages/session/session-format-catalog/src/generated.ts
```

### 22.3 rc.2 增量（dsh-v0.2.0-rc.1 → dsh-v0.2.0-rc.2，2026-09-29，187 commits）

**结论：本节上方的 §22.1 / §22.2 全部原样适用于 rc.2，无新增必做项。** rc.2 没有触及任何插件契约：

| 契约 | rc.2 核对 | 结果 |
|------|-----------|------|
| peer 兼容性校验 | `git diff dsh-v0.2.0-rc.1..dsh-v0.2.0-rc.2 -- packages/boot/app-boot/src/plugin-compatibility.ts` | **空 diff** |
| manifest / settings 核心 / 加载器 / HMR | 对应路径 diff | **空 diff** |
| 会话格式 | `SESSION_FORMAT_VERSION` @ `packages/core/session/src/types.ts` | **仍为 4** |
| 包结构 | `--diff-filter=ADR -- "*package.json"` | **无新增/删除/改名** |

增量变化（全部非 breaking）：

1. **`ask_user_question` `mode: 'timed'`**（opt-in，默认仍 `legacy` 阻塞 schema）：超时 → pending；迟到回答以 durable user 消息到达（source `user-question-reply`，same-version 持久化承认 `2026-09-21-user-question-reply`）；plan review 仍走阻塞 `ask()`。
2. `ui-user-questions` 问题卡契约**增量字段**（`waitState` / `countdown` / `channel` / `dismissal`；拒绝码 + `ASK_TIMED_OUT`），无字段删除。
3. Schedule 到期提醒首行框架统一为 "This is a scheduled message from the user"（`SCHEDULED_MESSAGE_FRAMING`）。
4. 插件管理页升级引导文案改为"重装以升级"；cordis Client inspect 查询有界化（`clientInspectTimeoutMs`）；pi-ai 0.87.1。

详见 [../source-analysis/v0.2.0-rc.2/plugin-migration-guide.md](../source-analysis/v0.2.0-rc.2/plugin-migration-guide.md)。

### 22.4 0.2.1-alpha.1 增量（dsh-v0.2.0-rc.2 → dsh-v0.2.1-alpha.1，2026-10-03，266 commits）

**结论：核心契约继续零 diff——peer 范围 `>=0.2.0-rc.1 <0.3.0-0` 覆盖 0.2.1 线，manifest schema / settings 核心 / 加载器 / 会话 V4 未动，无新增持久化承认。** 但本版有**四处官方升级指南级变化**（`docs/upgrade-guide/v0.2.0-rc.2/`），其中两处直接改写插件契约的边缘：

| 契约 | 0.2.1-alpha.1 核对 | 结果 |
|------|---------------------|------|
| peer 兼容性校验 | `git diff dsh-v0.2.0-rc.2..dsh-v0.2.1-alpha.1 -- packages/boot/app-boot/src/plugin-compatibility.ts` | **空 diff** |
| manifest schema / settings 核心 / 加载器 | 对应路径 diff | **空 diff**（`util/package-manifest/src/types.ts` 仅 icon 注释更新：允许来自导出 `<specifier>/icon`） |
| 会话格式 | `SESSION_FORMAT_VERSION` @ `packages/core/session/src/types.ts` | **仍为 4** |
| 包结构 | `--diff-filter=ADR -- "*package.json"` | **4 增（tool-schedule / claude-code-mods / client-ui-claude-code-mods / session-inspector）/ 1 删（runtime-diagnostics/invariants）/ 1 改名（experimental/schedule-bundle → inspector-profile）** |

四处指南级变化（前两处为插件必做项）：

1. **子路径插件显示面换代** 🔴：subpath 不再读 `<subpath>/package.json`（`8339f16c1d`）——标题/简介只认 `<subpath>/locale/*.json` 的 `meta`，图标只认导出 `<subpath>/icon`；包根插件保留 package.json 文案 + `icon` 字段（缺省回落导出 `./icon`，优先级 `d12257c959`）；`verify-package-meta` 拒绝解析到 build 产物的 manifest 导出（`f8a274b76e`）。症状是管理页**可见降级**（无标题/图标），非静默失效。
2. **runtime invariants 全家删除** 🔴：`@deepseek-ai/dsh-invariants`、`InvariantRegistry` 等符号、`*/invariant` 子路径导出、sdk-minimal 5 行移除（`f028f25667`）；引用行加载失败（`patch: entry not found`）；`credentials/reference-updated`、`credentials/record-updated`、`authorization/settled`、`llm/adapters-updated` 四发射器**包容并日志记录**监听失败、不再 rethrow `INVARIANT`——依赖 rethrow 上报的插件改自建通道。
3. **schedule-bundle 退役** 🟡：Web 组合全 profile 挂载 `schedule`/`ui-schedule`；`time-context` 与四工具改由 preset 声明（`standard`/`cordis`/`ptc` 有、`minimal` 无；工具经新包 `@deepseek-ai/dsh-tool-schedule`）；加载 profile 自动摘 bundle 并重写 `package.json`；**顶层 `time-context` override 不再命中**（§22.2 与 v0.2.0-migration.md §二的"改引 bundle"处方作废）；子代理侧 preset `toolFilter.deny` + service 结构化拒绝。
4. **插件生命周期放宽** 🟢：GUI install/enable/disable/remove 后运行时解析即时刷新（覆盖安装仍 `restart-required`；无 HMR 时停用的启动 bundle 插件继续跑）；HMR 新增 `PackageManifests.invalidate()`——纯配置型 manifest 变更**不再触发模块重载**（`6fe4a2e184`，新 `packages/boot/hmr/src/package-manifest.ts`）。

其余增量：composer stats dock `stats` 拆 `activity`/`usage`（按 id 替换 pills 的插件改 id）；Claude Code mods 桥（experimental `defineMod`）+ Web band；Session 检查器族；桌面默认 OS 分配端口；公网部署需显式 public URL。

详见 [../source-analysis/v0.2.1-alpha.1/plugin-migration-guide.md](../source-analysis/v0.2.1-alpha.1/plugin-migration-guide.md) 与 [v0.2.0-migration.md](v0.2.0-migration.md) §九。

## 二十三、会话导航静默删除：`sessions.open` / `list.current` → `uiWorkspace.openSession`（0.1.6-alpha.2 起）⚠️

> 2026-10-01 增补。来源：`dsh-search-index` 内容跳转失效复查 + `dsh-arrowkey-nav` 方向键失效根因分析双插件实证。
> 两个插件家族在同一宿主断点上先后翻车，且**翻车形态都是静默 no-op、console 零信号**，故单独立节。
> 与 §二十一（0.1.6/0.1.7 速查，基线遗漏订正见其 21.1 末注）、[upgrade-pitfalls.md](upgrade-pitfalls.md) 配合阅读。

### 23.1 事实：一次提交删了两个消费面

删除发生在 **`dsh-v0.1.6-alpha.1` → `dsh-v0.1.6-alpha.2`**，单提交 **`6830e1460d`**（`refactor(session-controller): own Client Session generations`）同时移除：

| 被删消费面 | 末次存在的位置（alpha.1） | 用途 |
|---|---|---|
| `ISessions.open(id)` | `packages/api/session-controller/src/client/contract/sessions.ts:44` | 客户端打开/切换会话 |
| `SessionListState.current` | `packages/api/session-controller/src/client/sessions/service.ts:74`（接口）、`:235`（空态初始化） | 读取"当前会话" |

同 commit 在 `contract/sessions.ts:50` 留下归属声明注释，**alpha.2 至 0.2.0-rc.2 逐字未动**：

```
/** Host catalog and local reference-source counts; navigation belongs to view owners. */
```

### 23.2 逐 rc 版本存在性矩阵（10 个 tag 逐一核证）

| 宿主 tag | `ISessions.open` | `list.current` | `uiWorkspace.openSession`（navigation.ts 实现行） |
|---|---|---|---|
| `dsh-v0.1.5-rc.2` / `rc.3` | ✅ | ✅ | ✅（已存在） |
| `dsh-v0.1.6-alpha.1` | ✅（`contract:44`） | ✅（`service:74`） | ✅ |
| **`dsh-v0.1.6-alpha.2`** | ❌ **删除** | ❌ **删除** | ✅（`:161`） |
| `dsh-v0.1.7-alpha.1` / `alpha.2` / `rc.1` | ❌ | ❌ | ✅（`:200`） |
| `dsh-v0.1.7-rc.2` | ❌ | ❌ | ✅（`:199`） |
| `dsh-v0.2.0-rc.1` / `rc.2` | ❌ | ❌ | ✅（`:200`） |

替代面声明（**全区间稳定**，迁移一次即可跨 0.1.6-alpha.2 ~ 0.2.0 全部 rc）：

- `uiWorkspace.openSession(target: SessionTarget): void`，契约声明在 `packages/client/ui-workspace/src/client/navigation.ts:34`；
- `SessionTarget = SessionId | SubagentAddress`（`packages/api/session-controller/src/client/contract/sessions.ts:22`，0.1.6-alpha.2 与 0.2.0-rc.2 同为 `:22`）——**直接传会话 id 字符串即可**；
- 备选：`sessions.retain(target, { source: 'mainView' })`（`contract/sessions.ts:58`），但那是"保留"语义，导航请走 `openSession`（宿主侧边栏自身即走它，`tree.ts:38-41` 推导当前会话：扫 `byId` 找 `retainedBy.mainView > 0`）。

### 23.3 失效机理：为什么 typecheck 全绿、console 无声

1. **静默守卫**：插件普遍以 `if (typeof sessions.open === 'function') sessions.open(id)` 调用（防御旧宿主的家规写法）。方法被删后守卫为 false → **点击无动作、无报错**。`dsh-search-index` 的内容跳转、`dsh-arrowkey-nav` 的全部方向键，都死在这一行。
2. **typecheck 零信号**：插件家族不 import 官方包，服务面全是本地手写结构接口 + `as` 强转软读——`tsc` 根本不从宿主包解析这些类型，**宿主删方法不产生任何编译错误**。
3. **声明层对齐 ≠ 行为面兼容**：两个插件的 compat 换代（engines / peers / lockfile / manifest）都做完且发布，行为面未复测，带着断点上了线。**换代的发布物必须在目标宿主上点一遍核心动作**（本节案例：点一次搜索结果 / 按一次方向键）。

### 23.4 迁移写法（单点派发 + 回落，两条线同一份）

```ts
/** 0.1.7+ 会话导航面（宿主自 0.1.6-alpha.2 起归属 uiWorkspace）。 */
export interface SwitchUiWorkspaceService {
  openSession(target: string): void
}
/** pre-0.1.6-alpha.2 旧面，仅作回落保留。 */
export interface SwitchSessionsService {
  open(id: string): void
}

/** 单点派发：uiWorkspace 优先 → sessions.open 回落 → 双缺静默（不炸面板）。 */
export function openSessionThrough(get: (name: string) => unknown, sessionId: string): void {
  const uiWorkspace = get('uiWorkspace') as SwitchUiWorkspaceService | undefined
  if (uiWorkspace !== undefined && typeof uiWorkspace.openSession === 'function') {
    uiWorkspace.openSession(sessionId)
    return
  }
  const sessions = get('sessions') as SwitchSessionsService | undefined
  if (sessions !== undefined && typeof sessions.open === 'function') sessions.open(sessionId)
}
```

三条纪律：

- 服务名**点击时惰性解析**（`ctx.get`），不要 eager inject——客户端插件加载序早于 session-controller / ui-workspace，eager 捕获 `undefined`（0.1.x 时代踩过，dsh-search-index 注释在案）；
- "当前会话"不得再读 `list.current`，复刻宿主推导：`Object.values(byId).find(s => (s.retainedBy?.mainView ?? 0) > 0)?.id`（宿主 `tree.ts:38-41` 同款）；
- 派发逻辑抽成**可单测纯函数**，用测试钉住三分支（新面 / 旧面回落 / 双缺静默）——静默降级正是 no-op 断裂的藏身处。范例：dsh-search-index `tests/client-open-session.test.mjs`。

### 23.5 已知受害者与修复存档

| 插件 | 受害版本 | 断点 | 修复 |
|---|---|---|---|
| dsh-search-index | 0.5.x（compat/0.1.7）、0.6.0（main） | 内容/标题搜索点击跳转 | 0.6.1（`94e5eef`）/ 0.5.8（`b4e673e`），`openSessionThrough` |
| dsh-arrowkey-nav | 0.3.3（compat/0.1.7）、0.4.0（main） | 方向键切换 + `list.current` 双断 | 主线已落地 `plan.uiWorkspace.openSession`；0.1.7 回移植待办 |

### 23.6 可复核命令

```bash
repo=E:/test/rewrite-agently/deepseek-harness

# 存在性矩阵复扫（预期：alpha.1 有 / alpha.2 起无）
for t in dsh-v0.1.6-alpha.1 dsh-v0.1.6-alpha.2 dsh-v0.1.7-rc.2 dsh-v0.2.0-rc.2; do
  echo "$t open=$(git -C $repo grep -c 'open(id' $t -- packages/api/session-controller/src/client/contract/sessions.ts | wc -l) current=$(git -C $repo grep -c '  current' $t -- packages/api/session-controller/src/client/sessions/service.ts | wc -l)"
done

# 移除提交（预期 6830e1460d refactor(session-controller): own Client Session generations）
git -C $repo log --oneline dsh-v0.1.6-alpha.1..dsh-v0.1.6-alpha.2 -S"open(id" -- packages/api/session-controller/src/client/contract/sessions.ts

# 归属注释（alpha.2 起固定在 :50）
git -C $repo grep -n "navigation belongs to view owners" dsh-v0.1.6-alpha.2 -- packages/api/session-controller/src/client/contract/sessions.ts

# 替代面（各 tag 实现行号见 23.2 表）
git -C $repo grep -n "openSession(target: SessionTarget): void {" dsh-v0.2.0-rc.2 -- packages/client/ui-workspace/src/client/navigation.ts

# 插件侧复发体检：两条 grep 都应为 0 命中（或在 openSessionThrough 单点内）
grep -rn "sessions\.open\|list\.current\|state\.list" your-plugin/src/
```

---

## 二十四、v0.2.1-alpha.2 接缝增量（2026-10-11，`dsh-v0.2.1-alpha.1 → dsh-v0.2.1-alpha.2`）

### 24.1 能力缝增删（§21.9 口径）

`docs/capability-seams.md` 生成区实测 **+4 缝/服务、0 删除**：

| 新缝 | 提供方包 | 主要消费者 |
|---|---|---|
| `ctx.workingDirectory` | `packages/session/working-directory` | `tool-working-directory`、`tool-fs`、`tool-bash`、`tool-pwsh`、`subagent`、`sdk-jsonrpc-server`（接替 loop 内置 `{{cwd}}` 与子代理 `cwd` 配置键，两者本版删除） |
| `ctx.worktrees` | `experimental/worktree` | `tool-worktree`（保留式 Git worktree 创建/进入） |
| `ctx.translator` | `experimental/translator` | 匿名文本翻译（Google/Bing/DeepSeek Flash） |
| `ctx.cotTranslation` | `experimental/client-ui-cot-translation` | 思维链翻译 Remote（`cot-translation-bundle` 挂载） |

### 24.2 插件契约面 zero-diff 检查（逐面实测）

| 面 | 路径 | 结果 |
|---|---|---|
| peer 闸门 | `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff** |
| settings 核心 | `packages/settings/` | +1/−1（仅 package.json 版本号）＝实质零 diff |
| vendor | `vendor/cordis/`、`vendor/schemastery/` | **零 diff**；`vendor/loader/` 仅 peer `node-addon-require-builtin` ^0.1.6→^0.1.9 |
| HMR 包过期 | `packages/boot/hmr/src/package-manifest.ts` | **零 diff**（a1 新增机制未续改） |
| locale/图标装载 | `packages/boot/app-boot/src/package-meta.ts` | +5/−4：`realpathSync`→`realModuleFile` 软链加固，接口形状不变 |
| 槽位面 | `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | +109/−25：新增 `conversation.chat.flow`、`conversation.chat.reasoning.body`；`chat.node`/`input.activity` `declaredBy` 由 `conversation.view` 移位；**无删除槽** |
| 技能面 | `packages/skill/` | `skill-badge` 迁 experimental；`tool-skill` inject 加 `workingDirectory`；**`ctx.skills` provider 接口形状不变**（dsh-docs-deliverables-skill 免改） |
| 会话格式 | `packages/core/session/src/types.ts:89` | `SESSION_FORMAT_VERSION` 保持 **4**；`docs/persistence-changes/` +20 文件＝**5 条同版本加性承认** |

### 24.3 对既有结论的影响（接缝变化趋势）

- **三代 waist / volatile / 双闸门结论续有效到 0.2.1-alpha.2**：settings 核心、schemastery、cordis、loader、闸门判定面全零 diff——§十七~二十的处方与 0.2.0 迁移清单免改。
- **收缩重心迁移**：a1 收的是"安装/挂载/显示"（bundle 退役、subpath 显示、invariants），a2 收的是**编排 API 与 provider 面**（subagent 激活换代、session-title 三导出删除、`BundleInfo` 必填 `official`/`availability`、`{{cwd}}` 删除）。对插件作者最高危两项：读 bundle 卡片/详情槽的**精确断言方**与写过 `{{cwd}}` 的 **persona/preset suffix 作者**。
- 指南级 breaking ×10 的逐条处方不在此重复：见 [v0.2.0-migration.md](v0.2.0-migration.md) §十与 [../source-analysis/v0.2.1-alpha.2/plugin-migration-guide.md](../source-analysis/v0.2.1-alpha.2/plugin-migration-guide.md)。

### 24.4 可复核命令

```sh
# 契约面 zero-diff 复扫
git -C $repo diff --shortstat dsh-v0.2.1-alpha.1..dsh-v0.2.1-alpha.2 -- packages/boot/app-boot/src/plugin-compatibility.ts packages/settings vendor/cordis vendor/schemastery packages/boot/hmr/src/package-manifest.ts
# 能力缝增删（§21.9 口径）
git -C $repo diff dsh-v0.2.1-alpha.1..dsh-v0.2.1-alpha.2 -- docs/capability-seams.md | grep -E "^\+.*ctx\.(workingDirectory|worktrees|translator|cotTranslation)"
# 持久化承认（5 条）
git -C $repo diff --name-status --diff-filter=A dsh-v0.2.1-alpha.1..dsh-v0.2.1-alpha.2 -- docs/persistence-changes/
```

---

## 二十五、v0.2.1-alpha.3 → rc.1 接缝增量（2026-10-17，尾版收口）

### 25.1 alpha.3：闸门零 diff，消费契约三类换代

- 契约面复扫：`plugin-compatibility.ts` / settings 核心 / vendor cordis·schemastery **零 diff**（a.2 结论继续成立）；`SESSION_FORMAT_VERSION` 恒 4，+2 同版本承认（job-session-lifecycle、user-rpc-principal）。
- 官方指南 14 篇；必做六类：JSONL 命名空间导入 / JobId `<kind>-<short-uuid>`（删 `executionId`）/ 子代理 `persona`·`toolFilter`→`agentPreset` / `installBundle` 已装报 `already-installed`（先 remove）/ 凭据存储>env / 非页面 Connection 默认 `interactions:'none'`。
- 槽面：`conversation.message.images` **改名**入 chat 家族（旧名注入静默失效，§十九槽位纪律再验证）；新缝 `ctx.remoteAccess`/`ctx.webApp`。
- 详单：[../source-analysis/v0.2.1-alpha.3/plugin-migration-guide.md](../source-analysis/v0.2.1-alpha.3/plugin-migration-guide.md)。

### 25.2 alpha.4：装载闸门换代（本篇多处「只读 peers、不读 engines.dsh」结论的**时代边界**在此）

`packages/boot/app-boot/src/plugin-compatibility.ts` +41/−27（指南 `docs/upgrade-guide/v0.2.1-alpha.3/plugin-engines-dsh/`）：

| | ≤0.2.1-alpha.3（§二十一时代） | ≥0.2.1-alpha.4（含 rc.1） |
|---|---|---|
| `engines.dsh` | 不被读（写了无效，仅元数据卫生） | **存在即单独裁决**，dsh peers 全忽略；`workspace:` 值判不兼容；非字符串=拒载 |
| dsh peers | 唯一开关（§21.4 全套规则仍适用于无 engines.dsh 的包） | 仅当无 `engines.dsh` 时回落（规则逐字不变） |
| 拒载记录 | `PluginCompatibility.peers` | 改名 **`requirements`**（`IncompatiblePlugin` 同步；engines 判定键 `engines.dsh`，peer 判定键包名） |
| 豁免 | `allow-version` 精确键 | 不变 |

**对 §C 双闸门口径的重写**：旧时代「engines/peer 不一致 = P2 元数据卫生」；新时代若包声明了 `engines.dsh`，它就是 **P0 装载生死字段**（范围写窄=自锁）。sync-hosts 单源下发时必须同源同范围（或直接省略 engines.dsh 维持 peer 时代行为）。

其伞行为变化：解析图前先比宿主 release，**跨宿主 release 的插件更新不自动应用**并弹重载提示；插件市场进门（`ctx.pluginMarket` 缝 + `plugins.tab` 槽，安装原语仍走 plugin manager）。

### 25.3 alpha.5 与 rc.1

- a.5：`AccountBonusNotification` 形状放宽（可选 JsonValue 元数据 / `orderId` 任意串 / 空 `expiresAt`=永久 / 新增可选 `title`）；新槽 `conversation.input.model.label`；PTC 指令组合化。闸门/包结构/承认零变化。
- rc.1：**纯版本 bump**（355 个 package.json ±355，零代码）；唯一动作是把 runtime 字符串 `0.2.1-rc.1` 纳入命中判定（`^0.2.1-alpha.1` 经 includePrerelease 可命中；精确枚举止于 alpha.5 的写法会漏）。vendor 转正式线（cordis 4.0.5 / schemastery 3.18.5 / hmr 1.0.20）。
- 缝总账：a.3→rc.1 累计新缝 3（remoteAccess/webApp/pluginMarket），删除 0；包结构 +10。

### 25.4 可复核命令

```sh
# 闸门换代位置一分不差：a.3 零 diff、a.4 非零、a.5/rc.1 零 diff
git -C $repo diff --shortstat dsh-v0.2.1-alpha.2..dsh-v0.2.1-alpha.3 -- packages/boot/app-boot/src/plugin-compatibility.ts   # 空
git -C $repo diff --shortstat dsh-v0.2.1-alpha.3..dsh-v0.2.1-alpha.4 -- packages/boot/app-boot/src/plugin-compatibility.ts   # +41/-27
git -C $repo diff --shortstat dsh-v0.2.1-alpha.4..dsh-v0.2.1-rc.1   -- packages/boot/app-boot/src/plugin-compatibility.ts   # 空
# rc.1 = 纯 bump
git -C $repo diff --name-only dsh-v0.2.1-alpha.5..dsh-v0.2.1-rc.1 | grep -v 'package.json$'                              # 空集
```

## 二十六、v0.2.2 线接缝速查（2026-11-16，事故驱动补档）

> 来源：dsh-live-token-stats 在 0.2.2-rc.3 宿主的 `useAnchoredPosition is not a function` 崩溃全链路取证（上游 PR #16/#17/#19 链）。本节补的是**导出面删除**这一类接缝——§二十二~二十五的差分方法（diff 包结构/闸门文件）对它不可见：API 从既有包里消失不产生包增删，也不碰 plugin-compatibility.ts。
> 全量处方见 [v0.2.2-migration.md](v0.2.2-migration.md)；本节只存结论与判据。

### 26.1 primitives 导出面实测（npm pack 解析 lib/index.js 的 export{} 块）

| 版本 | useAnchoredPosition | useDismissOnOutsidePointer |
|---|---|---|
| ≤0.2.1-rc.5 | 存在 | 存在 |
| 0.2.2-alpha.2 / alpha.3 / rc.1 | **仍存在** | 存在 |
| **0.2.2-rc.2 / rc.3 / rc.4 / rc.5** | **移除** | 存在 |

- 官方指南目录 `v0.2.2-alpha.2/css-anchored-menus/` 是**意图时点**；导出面落地在 **rc.2**。peer 上下界照指南标题版写会误挡 3 个仍兼容宿主——**边界必须真包实测，不抄文档标题**。
- 同包其它导出（图标、dismiss hook）全程未动：迁移时顺手给仍存在的导出写兜底 = 死代码。

### 26.2 被删 API 的三选一裁决

| 路线 | 判定 |
|---|---|
| 运行时 `typeof` 探测 + 自实现 fallback（=旧 §2.1 模式） | ❌ 探测**包私有导出**吞掉 peer 破坏，门禁永久失效；本库 §2 的时代局限由本节取代：仅限**同线 optional 能力**，跨线删除一律声明拦截 |
| 代码不动、peer 截在删除版之前 | ❌ 新宿主拒载，功能消失 |
| 迁 CSS Anchor Positioning + peer 同步翻线（`>=0.2.2-rc.2 <0.3.0-0`） | ✅ 纯 CSS 不依赖 primitives 导出，天然跨宿主线 |

能力降级**只允许**探测 W3C 标准（`CSS.supports('anchor-name: --probe')`）：桌面宿主 Electron ≥44（Chromium ~150）恒支持，但 `--profile web` 远程态跑在用户自选浏览器里，锚点支持无保证——分支按此态保留，非空集。

### 26.3 peer 写法纪律汇总（本轮四条沉淀）

1. 宿主口径 `includePrerelease:true`（§21.4）→ caret 是跨线假声明，显式上下界唯一安全。
2. 上界写 `-0`（`<0.3.0-0`），否则 `0.3.0-rc.*` 漏进。
3. 边界版本以**真包导出面**为准，不以指南/CHANGELOG 标题为准。
4. 代码迁移与 peer 翻面**同一变更落成对**，只改一边都是非法态。

### 26.4 0.2.2 线其余变更索引

rc.2 大重构车（seams 8 面重排 / 包 +6−5 / cookie 431 修复）与 rc.3 小补丁车（deepseekChatImport）详 [../source-analysis/v0.2.2-rc.2/README.md](../source-analysis/v0.2.2-rc.2/README.md)、[../source-analysis/v0.2.2-rc.3/README.md](../source-analysis/v0.2.2-rc.3/README.md)；闸门全线零 diff，§21.4/§25.2 规则原样适用。

### 26.5 rc.4 / rc.5 新增两类"差分法不可见"的接缝（2026-11-19 补）

这两车同样是**包结构零增删、闸门零 diff、slot/persistence 零 diff**，但插件可见行为变——是 26 节教训的延续：

| 车 | 变更 | 差分法为何看不见 | 插件侧判据 |
|---|---|---|---|
| **rc.4** | `CONTENT_REFUSED` 新错误码（`packages/llm/llm/src/error.ts:24`），DeepSeek `stop_reason: "refusal"` 不再报 `MALFORMED_RESPONSE`；**拒答轮先 yield 终态 usage 再 throw** | 只是往既有常量对象里加一行；`MALFORMED_RESPONSE` 仍存在（其它协议违规照用） | `grep -R "MALFORMED_RESPONSE" your-plugin/src`——把该码当"格式错误"分类/展示/告警的，需加 `CONTENT_REFUSED` 分支；按 `usage` 块累加计费的会开始统计到拒答轮（rc.3 前该轮无 usage 块） |
| **rc.5** | base 组合删 `searchProvider: deepseek-search-api`（`packages/bundle/base/cordis.patch.yml:488-491`），`dsh-web` 按模型路由自动选；`WebSearchRequest` 加可选 `llmProvider` | `capability-seams.md` 描述**一字未改**（缝名/类型/provider 列表全同），只是选择规则与默认值变了 | `grep -R "searchProvider\|ctx.web.search" your-plugin/src`——①**不要用 `config.searchProvider === undefined` 推断实际 provider**；②自调用 `ctx.web.search()` 不传 `llmProvider` = "不服务模型请求" = 旧行为（Search API）；③设置页文案锚 `DeepSeek（旧版）` 已 8 语改为 `DeepSeek 服务端搜索`，菜单变三项且默认选中「自动选择」 |

**共同结论**：0.2.2 线自 rc.2 起，破坏性变更的主要形态已从"包增删/闸门换挡"转向**语义与默认值级**——差分脚本必须额外核对 ①错误码常量表 ②出厂 `cordis.patch.yml` 默认 config ③缝方法的 JSDoc/选择规则 ④locale 键值，四者缺一就会漏判。

## 二十七、0.2.3 线开线接缝速查（2026-11-22，前置建档）

alpha.1/alpha.2 同日双车（`d98f5d685192` / `4b399c39a6d1`，PR #8945/#8961），**闸门 blob `2e4ca5736a77` 跨线保持（至 alpha.4 已在 11 个 tag 连续同一：0.2.2 七车 + 0.2.3 四车）**、`SESSION_FORMAT_VERSION` 恒 4、`error.ts` 零 diff——装载判据不变，变化在**环境地板 + 包结构 + 加性缝**三层，alpha.3/alpha.4 增量见 §28/§29：

| 接缝 | 版本 | 变更 | 插件侧判据 |
|---|---|---|---|
| **宿主 Node 地板** | ≥a.1 | `engines.node` `>=24.9.0` → **`^24.22.3 \|\| >=26.13.1`**（undici 2026-11 安全修复；指南 `v0.2.3-alpha.1/node-24-22-3/` a.2 落地） | 自托管 npm/源码部署钉版要跟；插件 package.json 无需改；桌面/SDK 捆绑运行时自带 24.22.3 不受影响 |
| **包结构 47 处重组** | ≥a.1 | 新 `connector/` 域 9 包；experimental 五包转正 `client/`+`extensions/`+`interaction/`；`credentials`→`account`；删 `tool-working-directory`/`ui-settings-plugins`/`ui-settings-plugin-inventory` | `grep -R "@deepseek-ai/dsh-credentials\|tool-working-directory\|ui-settings-plugins" your-plugin/src`——import 内部包路径的迁址；走 `ctx.*` 公开缝的零动作 |
| **新缝族（加性 ×10）** | ≥a.1 | `ctx.deepseekAuth`（DeepSeek 请求认证统一服务，base 默认挂载）/`ctx.cliAccounts`/`ctx.connectorAccounts`/`ctx.cuaPrograms`/`ctx.sessionStatus`/`ctx.upstreamSkills`/`ctx.mcpAccounts`/`ctx.mcpClientHost`/`ctx.remoteConnection`/`ctx.connection.authentication` | 全加性不删旧缝，不用零动作；DeepSeek 集成可改从 `ctx.deepseekAuth` 取认证态 |
| **持久化五类 event SHA 重算** | ≥a.1 | `user/message`/`system/message`/`developer/message`/`agent/inbox/spliced`/`session/title-llm-request` 载荷形状变化（catalog +473/−203）；新增 `workspace-root/change`、`action-cards/decision`（log-only） | 直接解析会话 JSONL 的工具跨版本按 SHA 分支（新旧行并存于历史会话） |
| **slot +1 `conversation.chat.aside`** | ≥a.1 | slot-catalog blob `617b47fe2f29`→`499e54817fd3`；single/session，transcript 旁 occupant（`--dsh-chat-aside-gutter`）；keyDomain 增 `reference.addToChat` | 想挂 transcript 旁面板的插件注入该槽（single 席位先到先得）；不用零动作 |

**与 §26 的形态对照**：0.2.2 线以「语义/默认值级静默变化」为主（探针结构性不可见）；0.2.3 开线则回到**结构性变化**（包重组 47 处、缝表重写）但闸门仍零换挡——差分脚本本轮要加核的第 5 处 = **包级 package.json 清单 diff**（47 处重组证明大线开线时差分法再次可见）。

**2026-11-27 复核（@alpha.2 `4b399c39a6d1`）**：npm 态未动（`latest`/`next`=0.2.2-rc.5、`alpha`=0.2.3-alpha.2，alpha.2 已持稳五日无新车）；上表五行的锚点逐条重跑仍成立。新增两条与本文档其他篇同源的实测补充：

- **设置面在 0.2.3 未断代**：`div.detailSections[data-plugin-config]` 位于 `packages/client/ui-plugin-manager/src/client/PluginManagerPage.tsx:729`（CSS `display:flex` 见 `PluginManagerPage.module.css:1528`），`plugins.{bundle.activation,item,bundle.config,row.config,detail.*}` 七槽在 `slot-contract.ts:143-185`——§二十六/§二十七的判据不变，仅行号漂移。
- **locale 面未断代但补了两条硬约束**：`LOCALE_IDS=['zh','en']` 未变；`locale/<lang>.json` 必须与 `en.json` 同目录，否则 `package-meta.ts:134-135` 抛 `must share the English locale directory`。详见 [i18n-multilingual-guide.md §9](i18n-multilingual-guide.md)。

作者面向的症状→处方卡片见技能包 `dsh-docs-deliverables-skill@0.2.1` 的 `dsh-plugin-peer-adapt`（0.2.2 线 `VD-021-022-01..06`、0.2.3 线 `VD-022-023-01..06`）。

可复核命令与逐版数据层 → [v0.2.3-migration.md](v0.2.3-migration.md)、[../source-analysis/v0.2.3-alpha.1/README.md](../source-analysis/v0.2.3-alpha.1/README.md)。

## 二十八、0.2.3-alpha.3 客户端换代接缝速查（2026-11-30）

> 来源：`dsh-version-docs-sync` 对 `dsh-v0.2.3-alpha.2 → dsh-v0.2.3-alpha.3`（`841f76d3c5`，npm `alpha` 现值）首跑。本车是 **0.2.3 线首个功能大车**（6033 files、5582 实质），与 §27 的 alpha.1/2（重组/近空）不同：**闸门 blob / locale / cordis-root / skill-seam / `SESSION_FORMAT_VERSION`(=4) / `engines.node` 零 diff 或值不变**，断裂集中在客户端运行时与导入面——差分脚本本车新增第 6 处需核 = **包根 export/stub 形态与 React 版本**（导出面从包根「消失」不产生包增删，也不碰 plugin-compatibility.ts，与 §26 同属「差分法不可见」类）。

| 接缝 | 版本 | 变更 | 插件侧判据 |
|---|---|---|---|
| **三包转 `immediately` 动态插件包** | =a.3 | `dsh-client-ui-{primitives,slots,dockkit}` 包根 `src/index.ts` 删→stub `src/index.js`（仅 `apply(){}`）；导出迁 `src/client/index.ts`→`lib/client.js`；`types`→`lib/types/client/`；新增 `./client` export + `dsh.client{immediately:true}` | 从包根 import **值**运行期拿空；改写 `<package>/client`。TS 类型面保留兼容（root types 与 /client 同一声明），故 tsc 可过、崩在运行期。`dsh-client-store` 不变 |
| **React 18 → 19** | =a.3 | 共享模块表 18.3→19.3，不再支持 18；ui-primitives devDep `^18.2.0`→`^19.3.1` | 自带 React 18 副本的元素不渲染；`ReactDOM.render`/`findDOMNode`/字符串 ref/函数组件 `defaultProps` 等抛错；ref 现为普通 prop |
| **新错误码 `INVALID_TOOL_ARGUMENTS`** | =a.3 | `error.ts` +1/0 删；非法工具参数从 `MALFORMED_RESPONSE` 独立，入默认 `retryableCodes` | 按错误码分类 error finish/`turn/end` 处补该码；自定义 `retryPolicy` 酌情加；`ctx.llm.providerRetryPolicy(<provider>)` 校验 |
| **General Settings 行迁 group item 槽** | =a.3 | slot +12/0（`settings.general.group` + 5 .item 子槽等）；内置行从 `settings.general.item` 迁入 group item 槽 | shadow 内置行的旧「`settings.general.item`+行 ID」不再遮蔽→改目标槽 + `PropsRuntime` 泛型；加性贡献仍支持 |
| **seams +8 / 包 406→428** | =a.3 | 新缝 `connectors`/`environments`/`im`/`piAiProviders`/`readAloud`/`sharedTexture`/`textToSpeech`/`tools.execute`；`tool-executor-{native,ptc}`→`tool-registry-*`、`document/tool-office`→`tool-document`；新增一批 `experimental/*` | 加性/重命名；走公开 `ctx.*` 缝零动作；import 宿主内部包路径者跟改名 |

**指南目录名 ≠ 落地版本（本车又一例）**：+30 指南全挂 `docs/upgrade-guide/v0.2.3-alpha.2/` 目录（含 `client-packages-dynamic-plugins`、`react-19-client-runtime`、`general-settings-group-slots`、`invalid-tool-arguments-code`），但行为**落地在 alpha.3**——照目录名写 peer 上界会误挡 alpha.2。症状→处方卡片见技能包 `dsh-plugin-peer-adapt` 的 `VD-022-023-16..19`；逐版数据层 → [../source-analysis/v0.2.3-alpha.3/README.md](../source-analysis/v0.2.3-alpha.3/README.md)、[v0.2.3-migration.md](v0.2.3-migration.md) §四点五。

## 二十九、0.2.3-alpha.4 Session 数据层拆包接缝速查（2026-12-05）

> 来源：`dsh-v0.2.3-alpha.3 → dsh-v0.2.3-alpha.4`（`da0d9842537f`）= **737 commits / 4005 files / +141102 / −30538**。**闸门 blob `2e4ca5736a77` 11 tag 连续零换挡**、`SESSION_FORMAT_VERSION` 仍 **4**、根 `engines.node` 仍 **`^24.22.3 || >=26.13.1`**、`docs/persistence-catalog.md` event 名集合未变——**装载判据与会话文件框架零动作**，断裂在**服务归属与调用形态**（`dsh-session` 不再是插件）。差分脚本本车要加核的第 7 处 = **`packages/**/package.json` 的 `name`→是否带 `apply`**（插件退化为类型包不产生「包删除」，与 §26/§28 同属「差分法不可见」类）。

| 接缝 | 版本 | 变更 | 插件侧判据 |
|---|---|---|---|
| **`dsh-session` 不再是插件** | =a.4 | 无 `apply`/默认导出；`dsh-session-store`（`packages/core/session-store/`）提供 `ctx.sessions`；`Session`/`SessionStore`/`SessionPreparation`/`foldSurface`/`canonicalHeader`/`headerEquals`/`validateSessionLog` 等实现迁 `-store` | 组合行 `dsh-session` → `dsh-session-store`，否则 `invalid plugin, expect function or object with an "apply" method`；import 同上迁 |
| **会话构造改 `ctx.sessionData`** | =a.4 | 新包 `dsh-session-data`（抽象服务）+ `dsh-session-data-persisted`（提供者）；`Session.create/fromRestore`、`SessionStore.create/prepare/fork` 与四个 Options 类型全删；`/surface`、`/fork`、`/locale/*.json` 子路径删（`ERR_PACKAGE_PATH_NOT_EXPORTED`） | 改 `ctx.sessionData.create`、`open(id,{mode:'write'\|'read'})`、`ctx.sessions.prepare(data,opts)`、`parent.readonlyView().fork`、`Session.fromData(data,{mode:'create'\|'restore'})`；未挂提供者则 AgentLoop 不加载、创建失败；`foldRequestHeader` 无替代（最后一条 `request/header` + `canonicalHeader`，或 `session.requestHeader()`） |
| **空 seed 语义** | =a.4 | 显式 `seed: []` 且无 fork 血缘时不再在 seq 0 追加 `session/end-seed` | 后续事件 **seq 全体 −1**；按固定 seq/「第一条是 end-seed」定位的工具要改；`dsh-permission-presets` 按新会话记 `defaultPreset` |
| **Cordis 派发语义** | =a.4 | `ctx.emit()` 跑完所有监听器并把同步异常聚成 `AggregateError`（`errors` 按监听器顺序）；promise rejection 只记日志；当轮被移除的监听器不再执行（`emit/parallel/serial/bail/waterfall/events.dispatch` 一致） | `catch` 改按 `AggregateError.errors`；依赖「首错中断 → 后续不跑」的副作用要重审（现在一定会跑）；勾子/waterfall 移除监听器变确定性行为 |
| **槽 +2/−1 与 chat 渲染器** | =a.4 | 删 `conversation.session.panel.indicator`；新增 `conversation.chat.user-actions`、keyed `conversation.session.panel.activity.icon`；`conversation.chat.node` 渲染器改由槽 props 取 `usePresentation`，`PresentationInjected` 删 | 面板指示改 `ctx.sessionActivities.registerSource`；`ChatNodeHookContext.usePresentation`、`ChatPresentationPolicy.programCallsOpen` 变必填（tsc 断）；向被删槽注入 = 静默无渲染 |
| **工具父级令牌** | =a.4 | `ToolExecutionInput.parent`/`ToolExecution.parent` 由 token 变 `ToolCallParent = { token, environment }` | 构造处补 `environment`；结构相等比较要改 |
| **Remote 命名空间 + 外部依赖** | =a.4 | `session.modelCatalog`→`models.catalog`、`session.initializeDefaultModel`→`models.initializeDefaultModel`；`session/*WorkspacePath*`→`desktopFiles/canOpen\|open\|applications`；`nativeOpen` 配置 `session-controller` 行 → `workspace-files` 行；`workspaceDesktop()`→`hostDesktop()`；messageFeedback 先解析活会话，`feedback/committed` 删除；pi-ai `1.3.0`→`1.8.0`（目录 −310/+362，请求默认 7 条，413 → `CONTEXT_WINDOW_EXCEEDED`）；环境协议 `3`→`{major:1,minor:0}`，daemon `daemon-1.js`，旧 daemon 报 `ENVIRONMENT_DAEMON_UPGRADE_REQUIRED`；PTC 状态丢失走 `ptc-runtime/state-lost` | RPC/缝名不存在或配置加载失败（`nativeOpen` 留旧行）；自定义 PTC provider 调 `reportStateLoss(owner)` |
| **seams 缝名 +10/−1 / 包 428→444（+16/−0）** | =a.4 | 新缝 `ctx.sessionData`、`ctx.sessionAutoResume`、`ctx.toolEnvironments`、`ctx.environmentOption`、`ctx.remoteConfig`、`ctx.sidechat`、`ctx.imConnector`、`ctx.imConnectorController`、`ctx.modelController`、`ctx.desktopFiles`；移除 `ctx.sessionFileReferences`；新增 16 包（session-data/-store、session-data-persisted、ui-react、remote-config、experimental im/environment/session-auto-resume/tool-environment、fs-env、util/{bwrap,file-operations} 等） | 全加性（除 `sessionFileReferences`）；走公开 `ctx.*` 缝零动作；用 `ctx.sessionFileReferences` 的改 `session.readonlyView()`/desktopFiles 面 |

**`engines.node` 未变（本车明确）**：根 `package.json` 仍 `^24.22.3 || >=26.13.1`——§27 的部署面结论原样适用，无需再抬 Node。**枚举式 `engines.dsh` 清单**：本车闸门 blob 与 alpha.3 逐字节相同，只需补 runtime 字符串 `0.2.3-alpha.3`、`0.2.3-alpha.4` 两行（判定逻辑零动作）。

**指南目录名 ≠ 落地版本（第三例）**：+24 篇全挂 `docs/upgrade-guide/v0.2.3-alpha.3/`（`session-data-package`、`session-store-package`、`session-construction-data`、`session-empty-seed`、`cordis-emit-error-isolation`、`cordis-listener-removal-snapshot`、`pi-ai-request-defaults`、`environment-protocol-1`、`tool-call-parent`、`ptc-state-loss` 等），行为**落地在 alpha.4**。逐版数据层 → [../source-analysis/v0.2.3-alpha.4/README.md](../source-analysis/v0.2.3-alpha.4/README.md)、[v0.2.3-migration.md](v0.2.3-migration.md) §六。

---

## 三十、0.3.0-alpha.1 执行宿主改名接缝速查（2026-12-11）

> 来源：`dsh-v0.2.3-alpha.4 → dsh-v0.3.0-alpha.1`（`741a7ae1a55f`，2026-12-11 20:59 +08，**跨 minor 开线**）= **744 commits / 3763 files / +156644 / −34699**。**闸门 blob `2e4ca5736a77` 第 12 个连续同 blob tag**、`SESSION_FORMAT_VERSION` 仍 **4**、根 `engines.node` 仍 **`^24.22.3 || >=26.13.1`**——**装载判据与会话文件框架零动作**，断裂在**命名空间归属**（`environment*`→`exec-host*`、state 面上移 `sessionData`、创建面上移 `agents`、活动面改名 `sessionPanelActivities`）。差分脚本本车要加核的第 8 处 = **`grep -rn 'ctx\.environments\|ctx\.toolEnvironments\|ctx\.environmentOption'` 应零命中**（旧缝名整体消失，不是「改描述」）。

| 接缝 | 版本 | 变更 | 插件侧判据 |
|---|---|---|---|
| **`environment*` → `exec-host*` 全族改名** | =0.3.0-a.1 | 包（`dsh-environment`→`dsh-exec-host`、`-local`/`-ssh`/`-ssh-config`、`tool-environment`→`tool-exec-host`、`client-ui-environment`→`client-ui-exec-host`、`fs-env`→`fs-exec-host`）、插件 id、缝（`ctx.environments`/`environmentOption`/`toolEnvironments` → `ctx.execHosts`/`execHostOption`/`toolExecHosts`）、事件 `exec-hosts/change`、错误码 `ENVIRONMENT_*`→`EXEC_HOST_*`/`HOST_*`、错误类 `HostUnsupportedError`/`HostUnavailableError`、`ToolDefinition.environment`→`host`、`exec.environment`→`exec.host`、`ctx.tools.setEnvironments`→`setHosts`、持久 `data.environment`→`data.host`、投影 `workingDirectoryEnvironment`/`toolEnvironment`→`workingDirectoryHost`/`toolExecHost`、SSH daemon `~/.cache/dsh/daemon/daemon-1.js`、known_hosts `$DSH_HOME/state/exec-host-ssh/known_hosts` | 组合行与 **profile `dsh.profile.bundles` 里的 `dsh-client-ui-environment`** 都要改（后者 grep 插件源码抓不到）；`ctx.environments` 取到 undefined 即此条；`workspace-root/change` 的 `host?: {id,cwd}` 是新增可选字段，**无 host = 本地宿主**；旧 Session 的远程选择**不迁移**（新建或重选） |
| **Session State Map 迁入 `ctx.sessionData`** | =0.3.0-a.1 | `evaluateState` → `ctx.sessionData.register`（`session-data/src/data.ts:412`，返回 effect disposer、可 await 得 `SessionStateHandle`）；删 `checkpoint`/`restore`/`restoreFloor`/`viewCheckpoint`/`hydrate`/`cachedSnapshot`/`ProjectionCheckpoint*`；registry **inject `sessionData`、无提供者不激活**；新码 `SESSION_STATE_UNREGISTERED`（`data.ts:271`）、`SESSION_STATE_INVALID_PERSISTED_FORM`、`SESSION_STATE_VERSION_CONFLICT` | 组合里**先挂 `sessionData` 提供者再挂 `dsh-session-projection`**；checkpoint 手写逐键 `{ ver: meta.stateVersion, seq: meta.seq, val }`；释放的键仍可读（`meta.registered === false`）；Store 卸载后新建 Session 上 `toolHistory()` 抛 `SESSION_STATE_UNREGISTERED` |
| **投影停摆不再抛 / 发布一批一帧** | =0.3.0-a.1 | `apply` 抛错的单元停在已接受前缀、其它单元照跑、drive warn 一次；`ProjectionSnapshot` 加 `meta`（`seq`/`stateVersion`/`registered`/`error`）与 `error?`；`session.append([a,b])` 只发一次回调（最后成员 seq + 整批终值）；`seq` 语义改为 watermark；「先读」不再抑制帧；未比较过的 client-visible 单元首发一次当前视图 | 要旧行为显式 `if ('error' in snapshot) throw snapshot.error`；`handle.stateOf`/`readerFor`/deprecated `stateOf(key)` **仍抛**；缓存读（`getProjectionsFromCache`）**无停摆信息**（`meta[key].error` 恒 false）；按「一帧一事件」计数的测试要合并批次 |
| **`cachedPredecessorTitle` 删除** | =0.3.0-a.1 | `ctx.sessionProjectionCache.cachedPredecessorTitle(header)` 删；替代 `ctx.sessionProjections.getProjectionsFromCache(header, keys?, { acceptLowerFormatVersion })`——默认只接受同格式，`true` 额外接受**更低**格式（更高**永不**服务） | 先读当前格式再降级读低格式；Session 列表与 `list_session` 只读 `title`；`forge-panel` 变更请求流**不再要求** cache |
| **Agent 创建改 `ctx.agents`；`agents` 配置删除** | =0.3.0-a.1 | `AgentLoop.createAgent/resume/createFromData` 转 private（`agent-loop/src/index.ts:472`；工厂注册 `:192`）→ `ctx.agents.create/resume/createFromData`；`ctx.agentLoop.create` 保留；删 `CONFIGURED_AGENT_IDENTITIES_KEY`/`LauncherAgentIdentity`/`ConfiguredAgentIdentities`/`ctx.configuredAgentIdentities`；删 `agent-loop` 的 `config.agents[]` 与事件 `agent-loop/config-start-failed` | **`agents:` 行残留 = 配置校验失败**（含空数组）——这是「装上就起不来」；固定身份场景捕获 `SessionPersistenceNotFoundError` 再 create；`handle.dispose()` 挂 `ctx.effect()`；原 `config-start-failed` 监听器改处理 create/resume 的 rejection |
| **子代理 provider `prepareContinuable` 删除** | =0.3.0-a.1 | 改 `readonly continuable = true`；删 `ContinuableCreateRequest`/`ContinuableCreateSpec`；`inheritsParentContext: true` → 管理器 fork 父级已完成轮次；provider **不能返回 `seed`**；`childSessionMeta(parent, depth, preset)`（去掉 `isSeeded` 实参） | 管理器在传继承前缀时自标 `meta.isSeeded: true`；带种子子有 `header.isSeeded: true` + 继承前缀后的 `session/end-seed` |
| **`ctx.sessionActivities` → `ctx.sessionPanelActivities`** | =0.3.0-a.1 | `registerSource`→`register`；`SessionActivitySource`→`SessionPanelActivity`；`SessionActivityStatus`→`SessionPanelActivityItemStatus`（7 值）；`{id,status}`→`SessionPanelActivityItem`；三包删内部 prop/快照类型再导出（session-panel 13 个、jobs 2 个、agent-team 2 个） | 编译即断（`SessionPanelProps`/`SessionIsland`/`JobsSectionProps`/`TeamBoardProps` 等找不到）；替代导出 `SessionPanelSectionOwnerProps`/`PanelFoldProps`/`PanelDetailsProps`/`SessionPanelActivityItem*OwnerProps` |
| **槽 +5/−0** | =0.3.0-a.1 | `conversation.chat.selection-actions`（list/session）、`conversation.session.panel.activity.item.{content,details,status}`（keyed/session）、`devtools.bottom.tab`（list/root）；与 a.4 的 `activity.icon` 合成 activity item 席位族 | 全加性；但 a.4 删的 `conversation.session.panel.indicator` **仍无回归**（仍须改 `sessionPanelActivities.register` + `activity.icon`） |
| **seams +6/−3 / 包 435→445（+18/−8）** | =0.3.0-a.1 | 新缝 `ctx.cuaCompanionLauncher`、`ctx.deviceHub`、`ctx.execHostOption`、`ctx.execHosts`、`ctx.rewind`、`ctx.toolExecHosts`；删 `ctx.environmentOption`、`ctx.environments`、`ctx.toolEnvironments`（**全是改名，不是能力消失**）；新包含 `context/{latest-reminder,working-directory-context}`、`experimental/{app-cast,client-ui-exec-host,client-ui-rewind,client-ui-slot-inspector,cua-animations,exec-host*,tool-exec-host}`、`fs/fs-exec-host`、`host/device-hub`、`telemetry/host-environment`、`bundle/sdk-preset`、`client/ui-device-info`、`account/deepseek-chat-import` | 删的三条缝按 §1 换名；新缝全加性（不用就不动，且都需对应插件行在场） |
| **CWD 行迁插件 / chat 导入 bundle 退役** | =0.3.0-a.1 | `dsh-working-directory` 不再注册 `Current working directory` 行、不再每请求校验目录 → 新 `dsh-working-directory-context` 承接（`dsh-base`/`dsh-sdk-minimal` 已挂）；`dsh-deepseek-chat-import` 不再导出 `./cordis.patch.yml`、`dsh-web-app` 统一挂行、入口改 Settings → General、上限 512 MiB→**5 GiB**、新增 `stagingDirectory`、`archive`→**`archiveFd`** | **自建组合不用上述 bundle 的要补挂 context 插件**，否则请求里没有 CWD 行；profile 加载会自动摘除 chat-import bundle（外部工具写的 profile 要自己删）；行上写 `config` 会替换整段 → 需重述 `stagingDirectory` |
| **外部依赖与协议换代** | =0.3.0-a.1 | pi-ai `1.8.0`→**`1.9.0`**（目录 22 删 / 55 增；8 个 openrouter 容量下调；13 个 huggingface 推理档变化）；PTC `PROGRAM_PROTOCOL_VERSION` 5→**6**（新增可选 `disableNodeApi`，≤5 报 `bootstrap protocol mismatch`）；app-cast `frameRate` 30→**15**；macOS CUA `recentActivityWindowMs` 60000 lookback→**30000 watch**；Windows CUA 新增 `USER_ACTIVE`/`DESKTOP_QUEUE_TIMEOUT`/`INPUT_GAP_TIMEOUT`；SSH ripgrep 设置下沉 `bootstrap.ripgrep.*`（旧字段加载期报未知键）、SSH 默认供给托管 Node（要 PATH 写 `node: node`）；Forge 两联合类型加 `'tool-missing'`、`ForgeViewerQuery` 补三必填、`ChangeRequestSummary` 补 `state`/`createdAt`、`forgePanel.reviewLists` 参数变 `ForgeReviewQuery` | 被删模型 id 的 `modelOverrides` 报 missing-catalog 且新值被拒；自定义 `launch.bootstrapPath` 与单独装的 SSH helper **不随宿主更新**；CUA 三码都要停掉依赖的点击/输入；Forge 穷尽 switch 编译断 |
| **持久化 7 个 SHA 换值** | =0.3.0-a.1 | `SessionHeader`（`origin` 2→**3 变体**，+`rewind`）、`JsonlHeaderLine`、`event:user/message`（`source` 归属 +`latest-reminder`）、`event:developer/message`、`event:agent/inbox/spliced`、`event:session/title-llm-request`、`event:workspace-root/change`（`data.environment`→`data.host`，+`host?`）；**event 名集合未变（65 个）**，`SESSION_FORMAT_VERSION` 恒 4 | 解析 JSONL 的工具按 SHA 分支；**按 `UserMessage.source` 穷尽匹配的要补 `latest-reminder`**（TS 断、JS 静默走 default）；按 `SessionOrigin` 穷尽匹配的补 `rewind` |
| **data 服务绑定** | =0.3.0-a.1 | `new ArraySessionData(log, service)` / `new ReadonlyArraySessionData(log, service)`（`data-array.ts:40`）；`ReadonlyPersistedSessionData(log, service, options?)` 且**无 protected `ctx`**；服务随插件卸载/`fiber.restart()` 过期，过期后 `create`/`open` 在任何存储访问前抛 `SESSION_DATA_SERVICE_UNAVAILABLE`；替换服务**不收养**已有 data | 直接构造/继承这两个类的代码补第二参数；子类把 `ctx` 字段换成继承的 `service` getter；跨服务重载要 fork 的，通过**当前** `ctx.sessionData` 重新 open 再 fork |
| **⚠ 枚举上界失效** | =0.3.0-a.1 | `>=0.1.0-rc.8 <0.3.0-0` 这条「唯一安全」有界区间**在 0.3.0-alpha.1 上会拒载**（`0.3.0-alpha.1` 落在 `<0.3.0-0` 之外）——闸门 blob 没变，但判定输入的版本号跨 minor 了 | 跨 0.3 线写 **`<0.4.0-0`**（或 `>=0.1.0-rc.8 <0.4.0-0`）；枚举式清单补 `0.3.0-alpha.1` 一行 |

**`engines.node` 未变（本车明确）**：根 `package.json` 仍 `^24.22.3 || >=26.13.1`——§27/§29 的部署面结论原样适用，无需再抬 Node。**枚举式 `engines.dsh` 清单**：本车闸门 blob 与 alpha.4 逐字节相同，只需补 runtime 字符串 `0.3.0-alpha.1` 一行（判定逻辑零动作）——**但上界必须抬到 `<0.4.0-0`**，见末行。

**指南目录名 ≠ 落地版本（第四例）**：+22 篇全挂 `docs/upgrade-guide/v0.2.3-alpha.4/`（`exec-host-rename`、`exec-host-ssh-bootstrap-settings`、`exec-host-ssh-node-runtime`、`session-state-map`、`session-projection-publication`、`session-projection-stopped-units`、`projection-cache-cached-snapshot-options`、`session-data-service-binding`、`session-panel-activities-api`、`agent-creation-registry`、`declarative-agent-config`、`subagent-continuable-provider`、`unrecorded-session-preset`、`working-directory-context-plugin`、`deepseek-chat-import-bundle-retired`、`pi-ai-1-9-model-catalog`、`ptc-bootstrap-protocol`、`forge-tool-missing-failure`、`forge-viewer-list-queries`、`cua-macos-window-watches`、`cua-windows-user-active`、`app-cast-frame-rate`），行为**落地在 0.3.0-alpha.1**。逐版数据层 → [../source-analysis/v0.3.0-alpha.1/README.md](../source-analysis/v0.3.0-alpha.1/README.md)、[v0.3.0-migration.md](v0.3.0-migration.md)。

---

## 三十一、0.3.0-rc.1 接缝速查（2026-12-13）

> 来源：`dsh-v0.3.0-alpha.1 → dsh-v0.3.0-rc.1`（`bb6cdc38265d`，2026-12-12 18:18 +08，PR #10360）= **21 commits / 693 files / +3342 / −3647**。**闸门 blob `2e4ca5736a77` 第 13 个连续同 blob tag**、`SESSION_FORMAT_VERSION` 仍 **4**、根 `engines.node` 仍 **`^24.22.3 || >=26.13.1`**、`tool-catalog`/`primitives` 导出面/`persistence-catalog`/`settings` 包/`skill` 包/`vendor/cordis/src`**全零 diff**——**这是本库记录里第一台「代码面零动作车」**。差分脚本本车要加核的第 9 处 = **`grep -rn 'client-ui-rewind\|ctx\.rewind'` 应零命中（源码面）**。

| 接缝 | 落地 | 内容 | 处置 |
|---|---|---|---|
| **`client-ui-rewind` 整包撤场** | =0.3.0-rc.1 | `packages/experimental/client-ui-rewind` 全删（alpha.1 刚发 10 文件）；`ctx.rewind` 缝 **−1**（139→**138**，`docs/capability-seams.md` 与 `module-graph.md` 同步删）；`rewind.rewind` Remote + `RewindRequest`/`RewindResponse` 类型删（`cordis-host-runner/src/api-catalog.ts` 三块）；`conversation.chat.user-actions` 的 occupant `rewind-retract` 与 toast 席位 `rewind.overlay` 清空（**槽都在，occupant 没了**）；`config-catalog` 包行与 `subsystems/session.md` 的 `ctx.rewind — RewindController` 段删；包 445→**444** | 源码删 import（含子路径 `.`/`/client`/`/remote`/`/typert`/`/types`/`/cordis.patch.yml`/`/locale/*.json`）与 `ctx.rewind` 调用；`inject` 清单去掉 `'rewind'`（**否则静默等不到**）；profile 按官方四步清 `dsh.profile.bundles`/`cordis.patch.yml`/`--patch`/`compatibility.json`。⚠ **`SessionOrigin` 仍三变体、persistence 零 diff**——`origin:'rewind'` 的解析分支**要留着** |
| **槽 +1** | =0.3.0-rc.1 | `conversation.session.panel.activity.item.actions`，**keyed/session/inline**（`ui-session-panel/src/client/slots.ts:64`；owner props `SessionPanelActivityItemActionsOwnerProps` `:131`；inject 联合 `:355`）。语义：活动条目**行尾**操作位，占 key 后**取代该活动每行的 `goto` 箭头**（点行已导航），其后保留 `expand` 折叠箭头；对某 item 返回空则该列留白。已占 key：`subagents`（`client-ui-subagent` 的 `SubagentRowActions`） | 全加性，不用不动。要挂的先确认宿主该活动的 owner 会 dispatch 你的 key（当前只有 `subagents`）；**别自己再画 `goto`** |
| **CUA 偏好族补齐** | =0.3.0-rc.1 | `@deepseek-ai/dsh-cua` Config +**`blockAnimations: Volatile<boolean>`（默认 `false`）**（`cua/src/index.ts:607` 接口 / `:613` schema）；`ctx.computerUse` +**`@Remote animationsAvailable(): boolean`**；ui-cua 新实验缝 **`ctx.cuaAnimationPreference`**（`:586`，`{ blocked, onChange, register, available }`，与 `cuaPreviewPreference` 同形，本车抽成 `registerable()` 工厂 `:626`） | 加性；自实现 `computerUse` 服务要补 `animationsAvailable()`；要联动自绘动画就 `ctx.inject(['cuaAnimationPreference'])`——**该缝由 ui-cua 提供，自建组合不挂它则永远等不到**；只给用户开关就写行 `config:`（**patch 替换整段**，其它字段要重述） |
| **vendor 版本串** | =0.3.0-rc.1 | 18 个 `vendor/**/package.json` 各改 1 行：cordis `4.2.0-alpha.4`→**`4.2.0`**（转正）、cosmokit 1.10.0、element 0.3.1、fetch-file 1.0.4、group/hmr/include/loader/logger-console 1.2.0、http 1.6.1、schemastery **3.20.0**、timer 1.3.0、im/*（core 5.0.1、element/markdown 4.0.1、adapter-{lark,qq,telegram} 4.0.1）；**`vendor/cordis/src/**` 零 diff** | 零动作。**「4.2.0 转正」不是框架换代**——`ctx.root` 符号键、`Service.config`、`resolveIntercept`/`mergeIntercept`、`symbols.decorator`、inject 优先级、isolate 回落七项（§16/VD-022-023-08）原样。仓库里有 cordis 预发布串的顺手改 `^4.2.0` |
| **实验区内部改动** | =0.3.0-rc.1 | `app-cast`（`Capture.visit` 提到对外形状 + 按 `(windowId, sessionId)` 记忆已 dismiss 预览直到插件重启 + Retry RPC 精简）；`cua-animations`/`cua-windows`（原生 feedback / SharedJob 分工）；`ui-subagent`（`SubagentRowActions.tsx`，`SubagentCatalogInjected` **形状未变**）；`ui-session-panel`（`ActivitySection` 让位行尾列）；`ui-primitives`（`HoverCard` 内部，**导出面不变**） | 对外零动作。别 import 实验包内部路径（`app-cast/src/…` 等）——那从来不是契约 |
| **⚠ 枚举上界仍不覆盖** | 沿用 =0.3.0-a.1 结论 | `<0.3.0-0` 对 0.3.0 线（含 rc.1）**依然拒载**；闸门 blob 没变，变的是判定输入的版本号 | 写 **`<0.4.0-0`**；枚举式清单补 `0.3.0-rc.1` 一行（`next` 通道） |

**npm 通道（2026-12-13 复核）**：`latest` = **0.2.2-rc.5**（稳定通道未换线）、`next` = **0.3.0-rc.1**、`alpha` = **0.3.0-alpha.1**——rc 车只推 `next`，**别把 next 当 latest**。

**指南目录名 ≠ 落地版本（第五例）**：本车唯一新增指南 `client-ui-rewind-removed` 挂 **`docs/upgrade-guide/v0.3.0-alpha.1/`**，而删包**落地在 rc.1**（正文自称 "In 0.3.0-alpha.1 … shipped … The next release removes …"）。照目录名读会在 alpha.1 上把还在的包判成已删——**判删包一律 `git ls-tree -d` 看真文件**。前四例：`useAnchoredPosition` 挂 `v0.2.2-alpha.2/` 删于 rc.2；Node 地板挂 `v0.2.3-alpha.1/node-24-22-3/` 落地 alpha.2；0.2.3-alpha.3 的 24 篇落地 alpha.4；0.2.3-alpha.4 的 22 篇落地 0.3.0-alpha.1。逐版数据层 → [../source-analysis/v0.3.0-rc.1/README.md](../source-analysis/v0.3.0-rc.1/README.md)、[v0.3.0-migration.md](v0.3.0-migration.md) §十八。

## 三十二、0.3.0-rc.2 接缝速查（2026-12-17）

> 来源：`dsh-v0.3.0-rc.1 → dsh-v0.3.0-rc.2`（`3c8592f541`，PR #10504）。浅克隆里两 tag 只隔 **1 个 squash commit**，但 tag 间 diff 是 **4112 files / +19767 / −56664**（其中 **1885 个是 `.agents/notes` 内部笔记**，其余多为 docs 去行号与包迁址）。**闸门 blob `2e4ca5736a77` 第 14 个连续同 blob tag**、`SESSION_FORMAT_VERSION` 仍 **4**、根 `engines.node` 仍 **`^24.22.3 || >=26.13.1`**、`tool-catalog`/`primitives`/`llm/error.ts`/`vendor/cordis/src/context.ts`/`settings` 包/`skill` 包**全零 diff**；`persistence-catalog` 与 `config-catalog` blob 变了但**事实零变化**（只把 `Sources:`/`source` 的 `file:line` 收成 `file`）。本车主题 = **把 Computer use 从可选实验 bundle 收成内置插件设置**。

| 接缝 | 落地 | 内容 | 处置 |
|---|---|---|---|
| **`@deepseek-ai/dsh-cua-bundle` 整包退役** | =0.3.0-rc.2 | `packages/experimental/cua-bundle` 删（含 `cua.patch.yml`）；Computer use 改由内置 `ui-cua` 行提供：`@deepseek-ai/dsh-cua` Config +**`enabled: Volatile<boolean>`（默认 `false`）**（`packages/computer-use/cua/src/index.ts:602`/`:615`），apply 里 `ctx.reflect.provide('cuaEnabled', …)` + `onChange('enabled')`（`:631`/`:632`）；用户入口 = **Plugins → Built-in plugin settings → Computer use**；退役 patch 替代 = **`@deepseek-ai/dsh-web-app/cua.patch.yml`**（`packages/bundle/web-app/cua.patch.yml`） | 源码删该包 import/抄写；profile 由宿主 `packages/boot/app-boot/src/migrate-cua.ts` **自动迁移**：选中过 → 插 web 的 cua.patch 行 + `config.enabled: true` + 移除 `bundles`/`dependencies` 的退役包；**仅 dependencies 残留 → 只删依赖、不打开**。自建组合要自己挂 `ui-cua` 行并给 `enabled: true`（或直接挂 `dsh-computer-use` + provider；`cua-mcp` profile 自带 provider 不受影响）。发布说明写清「升级后到内置设置里打开关」，**授权保留** |
| **CUA 包群迁址（路径级）** | =0.3.0-rc.2 | 7 个 `package.json` 重命名：`experimental/{app-cast,cua,cua-animations,cua-macos,cua-mcp,cua-windows}` → **`computer-use/`** 同名、`experimental/frame-forwarding` → **`shared-texture/frame-forwarding`**；`experimental/` 子目录 89→**81**；包数净 **−1**。**包名全部不变** | 只断**路径级**引用：`file:`/`link:`/`import '…/src/…'`/tsconfig paths/vitest alias/CI 的 `grep packages/experimental`；走包名的导入**零动作**。CI 的目录断言改成「包名存在性」 |
| **槽 +1：`plugins.item.control`** | =0.3.0-rc.2 | keyed/root（`slot-contract.ts:168`），语义「内置项**卡片与详情页头共用**的一个可选控件」，按项注册 id 派发 key；已占 key `ui-cua`（`cua ComputerUseControl`）；`replaceRisk: shadows-shipped-ui`。同车 occupant 变化：`plugins.item`（`:166`）+`cua ComputerUseSettings id 'ui-cua'`；`plugins.bundle.activation`（`:156`）与 `plugins.bundle.config`（`:174`）各清掉 `cua … key '@deepseek-ai/dsh-cua-bundle'`（keyDomain 里的 key 同步去掉） | 全加性；**keyed 槽**（要 `key` 不是 `id`），owner 不 dispatch 即静默不渲染；在 bundle 槽上钉 `dsh-cua-bundle` key 的旧卡**本车起永不 dispatch**；`plugins.item` 仍是 `list`，顺序仍由 `order` |
| **官方 bundle 分档表** | =0.3.0-rc.2 | `EXTENSION_BUNDLES` −`cua-bundle` +`experimental-auto-review`（从 MORE 升档）；`MORE_BUNDLES` −auto-review；`EXPERIMENTAL_BUNDLES` −`cua-bundle` −`cua-mcp`；`HIDDEN_BUNDLES` 成员未变（仅顺序） | 宿主内部清单，**不是公开契约**：别断言内容；面向用户/文档把 CUA 描述成「内置插件设置」而不是「实验 bundle」 |
| **插件详情页 DOM 锚再漂** | =0.3.0-rc.2 | `PluginManagerPage.tsx` 的 `data-plugin-config` → **711 / 761 / 897 / 903**（rc.1 708/758/894/900，alpha.4 前 696/745/863/869）；CSS **零 diff**，`.detailSections` 仍 `display:flex; flex-direction:column`（`PluginManagerPage.module.css:1604`，旧文 `:1528` 过期） | `order` 压卡片手法**仍成立**；选择器按属性锚（`section[data-plugin-config]` / `div.detailSections[data-plugin-config]`），**行号别写进断言** |
| **vendor/im（Lark 适配器）源码变更** | =0.3.0-rc.2 | 9 个文件 / +358 / −30，全部在 `vendor/im/adapter-lark`（`card.ts`/`card-markdown.ts`/`post.ts` 改写 + `shared.ts` 增 ~89 行强调符/标点边界判定，goldens 与 spec 同步更新）；**`vendor/cordis` 仍 `4.2.0`、`vendor/cordis/src` 零 diff** | 只影响飞书卡片/post 的 markdown 渲染（强调符 `**`/`~~` 紧邻 CJK 标点的边界）；插件侧零动作，IM 集成方若自带分叉实现需跟 |
| **⚠ 枚举上界 / 通道** | 沿用 | `<0.3.0-0` 对 0.3.0 线（含 rc.2）**依然拒载**；闸门 blob 没变，变的是判定输入的版本号 | 写 **`<0.4.0-0`**；枚举式清单补 `0.3.0-rc.2` 一行（`next` 通道） |

**npm 通道（2026-12-17 实测）**：`latest` = **0.3.0-rc.2**、`next` = **0.3.0-rc.2**、`alpha` = **0.3.0-alpha.1**——**稳定通道本车起换到 0.3.0 预发布线**（此前「latest=0.2.2-rc.5、稳定通道没换线」的结论作废）；`latest` 与 `next` 同指本版，枚举清单补一行即可。

**指南目录名 ≠ 落地版本（第六例）**：本车新增两篇，`cua-bundle-retired` 挂 **`docs/upgrade-guide/v0.3.0-rc.1/`** 而行为**落地在 rc.2**；另一篇 `cua-native-cleanup` 挂 `v0.3.0-rc.2/`（源码构建者 `make clean` 报 `unknown entries remain` 的清理步骤——只删 `packages/experimental/` 下已无 `package.json` 目录里的 `native/.build/`、`native/bin/`、`cua-helper.json`，空 `native/` 也要 `rmdir`，**别碰 `packages/computer-use/`**）。前五例：`useAnchoredPosition` 挂 `v0.2.2-alpha.2/` 删于 rc.2；Node 地板挂 `v0.2.3-alpha.1/node-24-22-3/` 落地 alpha.2；0.2.3-alpha.3 的 24 篇落地 alpha.4；0.2.3-alpha.4 的 22 篇落地 0.3.0-alpha.1；`client-ui-rewind-removed` 挂 `v0.3.0-alpha.1/` 删于 rc.1。逐版数据层 → [../source-analysis/v0.3.0-rc.2/README.md](../source-analysis/v0.3.0-rc.2/README.md)、[v0.3.0-migration.md](v0.3.0-migration.md) §十九。

## 三十三、0.3.0-rc.3 接缝速查（2026-12-17）

> 来源：`dsh-v0.3.0-rc.2 → dsh-v0.3.0-rc.3`（`181d6850ad`，PR #10635，2026-12-16 14:24:43 +08）。车次体量（commits / files / +− 行）与「约 250 个文件只改 `version` 行」的判断不在此复述——主位 见 `v0.3.0-migration.md` §二十 20.1。**闸门 blob `2e4ca5736a77` 第 15 个连续同 blob tag**、`SESSION_FORMAT_VERSION` 仍 **4**、根 `engines.node` **值不变**、`tool-catalog`/`primitives`/`llm/error.ts`/`vendor/cordis/src/context.ts`/`settings` 包/`skill` 包/`persistence-catalog` **全零 diff**；`data-plugin-config` 行号**未漂**（仍 711/761/897/903）。本车主题 = **Computer Use 收口**：预览叠加层外置 + 阻塞审批加宿主级期限 + 两个默认值翻转 + Chat 收紧工具面。

> **本节只做「接缝 → 一句判据 → 卡片」的速查。** 适配动作、代码位置与完整因果一律在主位 `dsh-plugin-peer-adapt/references/version-delta-ledger.md` 的 VD 卡里（行号不在此复述——行号是消耗品）。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **新缝 `ctx.appCastOverlays`**（缝 **139 → 140**） | 每 key 单 owner、注册序即订阅序、disposer 只撤自己；`ctx.inject(['appCastOverlays'], …)`；**Host source 与 Client 槽必须成对**，只做一半永久无内容且不报错 | `VD-030-030-15` |
| **新 keyed 槽 `app-cast.overlay`**（槽 **151 → 152**） | `kind: 'keyed'` / `scope: 'root'` / `declaredBy` = `shell.overlay` children、`replaceRisk: 'shadows-shipped-ui'`；注册已占 key `cua-pointer` 会**替换**官方指针，不是叠加 | `VD-030-030-15` |
| **阻塞提问/审批的宿主级期限** | `AskUserQuestionRequest` 变互斥联合：`wait` 与 `timeout` **不能同时给**（类型错）；到期 `ASK_TIMED_OUT`、**Turn 保持活跃**、**不写权限决定** | `VD-030-030-16` |
| **新 Remote `watchTimeout` / `holdTimeout`** | 观察**不暂停**计时器，只有 `hold` 才永久解除；**别在本地算到期并自行拒绝**（挂起标签页必错） | `VD-030-030-16` |
| **Client 快照两个新字段** | `autoReject` 与可编辑的 `countdown` **语义不同，不能合并显示** | `VD-030-030-16` |
| **CUA `approvalTimeoutMs`** | 默认 **30000**、`false` = 无限期；**只在挂 `ui-cua` 的 profile 生效**（`cuaInputPreference` 不存在就完全不启用） | `VD-030-030-16` |
| **⚠ 两个默认值翻转** | **`ui-cua.enabled`** `false → true`、CUA **`offerSkill`** `false → true`——**编译期完全无感**，只在「用户升级后行为变了」这一刻暴露 | `VD-030-030-17` |
| **内置 `chat` preset 收紧** | 工具面只留 `web_search`/`web_fetch`，其余名返回 **`UNKNOWN_TOOL`**；Chat 不再发 CWD 行 | `VD-030-030-18` |
| **两个新配置面（收紧开关）** | `tool-registry-native.allow`（省略 = 全给、`[]` = 全不给）/ `working-directory-context.required`（`false` 只抑制**显示**，校验仍由宿主做） | `VD-030-030-18` |
| **⚠ 枚举上界 / 通道** | `<0.3.0-0` 对 rc.3 **依然拒载** → 写 **`<0.4.0-0`**；枚举式清单补 `0.3.0-rc.3` 一行 | `VD-030-030-19` |
| **明确零动作面** | 装载判据 / `SESSION_FORMAT_VERSION`(4) / `engines.node` 值 / 工具目录 / primitives 导出面 / 错误码集合 / 设置核心 / `ctx.root` / `data-plugin-config` 行号 / 包结构 452 → 452 | `VD-030-030-19` |

**npm 通道**：取值不在本节复述——主位 见 `v0.3.0-migration.md` §二十 20.1（带实测时间戳；单行在 §当前通道）。

**指南目录名 ≠ 落地版本（第七例）**：本车三篇新指南全挂 `docs/upgrade-guide/v0.3.0-rc.2/`、全落地在 rc.3（`chat-tools` / `computer-use-skill` / `cua-default-enabled`）——主位 见 `v0.3.0-migration.md` §20.5。

---

## 三十四、0.3.0-rc.4 接缝速查（2026-12-18）

> 来源：`dsh-v0.3.0-rc.3 → dsh-v0.3.0-rc.4`（`22a53e17f6`，PR #10727，2026-12-17 18:45:39 +08）。车次体量（462 files / +526 / −488，其中 **450 个只是 `package.json` 的 `version` 行**）与逐面实测不在此复述——主位 见 `v0.3.0-migration.md` §二十一 21.1。**闸门 blob `2e4ca5736a77` 第 16 个连续同 blob tag**、`SESSION_FORMAT_VERSION` 仍 **4**、根 `engines.node` **值不变**、能力缝仍 **140**、槽仍 **152**、`docs/upgrade-guide` 仍 **283**（+0）、包结构 **452 → 452**、`docs/{tool,persistence,config}-catalog.md` 与 `primitives` / `error.ts` / `settings` / `skill` / `vendor/cordis/src/` **全零 diff**。

> **本节只做「接缝 → 一句判据 → 卡片」的速查。** 适配动作、代码位置与完整因果一律在主位 `dsh-plugin-peer-adapt/references/version-delta-ledger.md` 的 VD 卡里（行号不在此复述——行号是消耗品）。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **`bash` 的 `description`：模型必填、执行期可省** | 模型 schema 的 `required` 仍是 `['description', 'command']`、描述文本不变；**执行/回放**接受省略（`BashToolArgs.description?`，rc.4 `:73`）；**传入了**就必须是非空白字符串（空白串由 `validateCommandArgs` 拒、`null`/数字由 schema 类型拒）；`presentCall` 省略时前景卡**无 `description` 键**、后台卡**无 `content` 键** | `VD-030-030-22` |
| **终端卡模型：省略 `description` 的 bash 识别** | 省略不再一律当持久 shell：仅当 `name === 'bash'` 且**结果块** `meta.cwd` 是绝对路径才当一次性命令（显示 cwd / 输出 / 退出码），否则 `persistent: true` 通用行；`description: null` / 空白 → 返回 `null` 退回通用行 | `VD-030-030-23` |
| **明确零动作面** | 装载判据（第 **16** 个连续同 blob）/ `SESSION_FORMAT_VERSION`(4) / `engines.node` 值 `^24.22.3 \|\| >=26.13.1` / 缝 140 / 槽 152 / 持久化 / 设置核心 / `ctx.root` / primitives / 错误码 / 工具目录 / 详情页行号（711/761/897/903）/ 指南 283→283 / 包结构 452→452 | `VD-030-030-24` |
| **⚠ 枚举上界 / 通道** | `<0.3.0-0` 对 rc.4 **依然拒载** → 写 **`<0.4.0-0`**；枚举式清单补 `0.3.0-rc.4` 一行；**本车起 `latest` 与 `next` 分开**（`latest`=0.3.0-rc.3、`next`=0.3.0-rc.4、`alpha`=0.3.0-alpha.1，2026-12-18 实测） | `VD-030-030-24` |

**指南目录名 ≠ 落地版本**：本车 `docs/upgrade-guide/` **零 diff**（283 → 283），没有新指南、也没有新例子——第七例（rc.3 三连）仍是最近一例，见 §三十三。

---

## 三十五、0.3.0-rc.5 接缝速查（2026-12-24）

> 来源：`dsh-v0.3.0-rc.4 → dsh-v0.3.0-rc.5`（`42235f1263a2e7bd2e07617d27f498dcbb77a261`，PR #11026，2026-12-23 14:40:44 +08）。车次体量（472 files / +749 / −530，其中 **450 个只是 `package.json` 的 `version` 行**）与逐面实测不在此复述——主位 见 `v0.3.0-migration.md` §二十二 22.1。**闸门 blob `2e4ca5736a77` 第 17 个连续同 blob tag**、`SESSION_FORMAT_VERSION` 仍 **4**、根 `engines.node` **值不变**、能力缝仍 **140**、槽仍 **152**、`docs/upgrade-guide` 仍 **283**（+0）、包结构 **452 → 452**、`docs/{tool,persistence,config}-catalog.md` 与 `primitives` / `error.ts` / `settings` / `skill` / `vendor/cordis/src/` **全零 diff**。

> **本节只做「接缝 → 一句判据 → 卡片」的速查。** 适配动作、代码位置与完整因果一律在主位 `dsh-plugin-peer-adapt/references/version-delta-ledger.md` 的 VD 卡里（行号不在此复述——行号是消耗品）。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **`pwsh` 的 `description`：模型必填、执行期可省**（rc.4 `bash` 的镜像） | 模型 schema 的 `required` 仍是 `['description', 'command']`、描述文本不变；**执行/回放**接受省略（`PwshToolArgs.description?: string`，rc.5 `:85`）；**传入了**就必须是非空白字符串（空白串由 `validatePwshArgs` 拒、`null`/数字由 schema 类型拒）；内联 `presentCall` 省略时前景卡**无 `description` 键**（`:617`）、后台卡**无 `content` 键**（`:611`）；`:640` 把模型 `required` 补回 | `VD-030-030-25` |
| **终端卡模型：省略 `description` 的一次性命令识别扩到 `pwsh`** | 不再限定 `name === 'bash'`：`oneShot = 'kind' in block && recordedAbsolutePath(block.meta, 'cwd') !== undefined`（`:214`）；不满足仍 `persistent: true` 通用行；`shellCall` 只接 `bash`/`pwsh`（`:201`）；`description: null` / 空白仍返回 `null` | `VD-030-030-26` |
| **新判据 `isStatuslessShellCall`：spill + 超时转后台尾标** | `PROMOTED_MARKER = /(?:^\|\n)\[still running after [^;\n]+ms; moved to background job [^\]\n]+\]$/`（`:255`，**尾标须在输出末尾**）；`isSpilledShellCall` 改名扩义为 `isStatuslessShellCall`（`:264`）= `hasSpillNotice(output) \|\| PROMOTED_MARKER.test(output)`；为真 → `terminalCardModel` 返回 `null`（`:352`）→ 可展开通用行，**无终端卡、无退出码、无完成状态**；显式 `run_in_background: true` 的结果短路返回 `false`，仍走后台 job 回执 | `VD-030-030-26` |
| **内部符号改名，不是公开 API 变更** | `isSpilledShellCall` → `isStatuslessShellCall` 位于 `terminal-card-model.ts`（ui-tool **内部模块**）；`packages/client/ui-tool/src/client/index.ts` 只再导出 `apply`/`inject` 与类型，包 `exports` 本车未改——只影响绕过 `./client` 入口、深导入 `@deepseek-ai/dsh-client-ui-tool/src/*`（或从源码路径 import）的代码；`bash-sample.tsx` 只跟改导入名 | `VD-030-030-27` |
| **明确零动作面** | 装载判据（第 **17** 个连续同 blob）/ `SESSION_FORMAT_VERSION`(4) / `engines.node` 值 `^24.22.3 \|\| >=26.13.1` / 缝 140 / 槽 152 / 持久化 / 设置核心 / `ctx.root` / primitives / 错误码 / 工具目录 / config-catalog / 详情页行号（711/761/897/903）/ 指南 283→283 / 包结构 452→452 | `VD-030-030-27` |
| **⚠ 枚举上界 / 通道** | `<0.3.0-0` 对 rc.5 **依然拒载** → 写 **`<0.4.0-0`**；枚举式清单补 `0.3.0-rc.5` 一行；**2026-12-24 实测** `latest`=0.3.0-rc.4、`next`=0.3.0-rc.5、`alpha`=**0.4.0-alpha.1**（alpha 通道已换到 0.4.0 线，不再指 0.3.0-alpha.1） | `VD-030-030-27` |

**指南目录名 ≠ 落地版本**：本车 `docs/upgrade-guide/` **零 diff**（283 → 283），没有新指南、也没有新例子——第七例（rc.3 三连）仍是最近一例，见 §三十三。

---

## 三十六、0.4.0-alpha.1 接缝速查（2026-12-24）

> 来源：`dsh-v0.3.0-rc.5 → dsh-v0.4.0-alpha.1`（`e018ed8b99eca2bef24dcd5299146e4e9ab002c4`，PR #11071，2026-12-23 21:11:00 +08）。**0.4.0 线开线车，迄今单车间隙最大**：5486 files / +159633 / −100495，`vendor/` 80 files / +4612 / −666；**36 篇官方指南一次性新增（跨 rc.2/rc.3/rc.4/0.4.0-alpha.1 四个目录）+1 篇删除**。逐面实测与指南清单在 [../source-analysis/v0.4.0-alpha.1/README.md](../source-analysis/v0.4.0-alpha.1/README.md)，作者面向全量处方在 [v0.4.0-migration.md](v0.4.0-migration.md)。闸门 blob `2e4ca5736a77` 第 **18** 个连续同 blob tag、`SESSION_FORMAT_VERSION` 仍 **4**（`:93`）、根 `engines.node` 值不变、`llm/error.ts` 与 `settings/src/index.ts` 零 diff、`ctx.root` 仍 property——**但跨 minor，上界 `<0.4.0-0` 同样不覆盖本车**。

> **本节只做「接缝 → 一句判据 → 卡片」的速查。** 完整因果、迁移样例与行号锚点一律在主位 `dsh-plugin-peer-adapt/references/version-delta-ledger.md` 的 VD 卡里（行号是消耗品）。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **⚠ 跨 minor：peer 上界** | `0.4.0-alpha.1` > `0.4.0-0`（semver 数值 `0` < 字母 `alpha`）→ `<0.4.0-0` **拒载**；支持 0.4.0 线写 **`<0.5.0-0`**；枚举式清单补 `0.4.0-alpha.1`；本包自身 `engines.dsh` 已抬为 `>=0.1.0-rc.8 <0.5.0-0` | `VD-030-040-01` |
| **能力缝 140 → 141（+3 / −2）** | +`ctx.auxiliaryModel`（core，owner `auxiliary-model`）；+`ctx.execHostPolicy`（service，**`ctx.toolExecHosts` 改名**）；+`ctx.worktreeUi`（service，owner `client-ui-worktree`）；−`ctx.toolExecHosts`（改名）；−`ctx.workflowEngine`（随 workflow/ralph 移除）。`ctx.execHostOption` owner 改 `client-ui-exec-host` 且语义改 host workspaces；`ctx.worktrees` 消费方增 `client-ui-worktree`、`experimental-client-ui-forge` | `VD-030-040-02` |
| **槽 152 → 160（+9 / −1）** | +`conversation.hero.headline`（hoc/root）、+`conversation.hero.workspace.mark`（list/session）、+`conversation.input.model.teamIcon`（single/session）、+`plugins.bundle.settings`（list/root）、+`plugins.item.preview`（keyed/root）、+`plugins.section.detail`（keyed/root）、+`sidebar.right.tab.document.office.pdf.action`（keyed/session）、+`sidebar.workspaces.header.action`（list/root）、+`workspace.dialogs.directoryFlow`（single/root）；**−`connectors.actions`**（list/root） | `VD-030-040-03` |
| **持久化 65 → 66 event** | +**`environment/change`**（SHA `720aefd2…`）；**5 个既有 SHA 换值**：`assistant/attempt`、`assistant/message`、`compaction/summary`、`llm/retry`、`turn/end`；删 Workflow payload 类型表；`llm/retry` 失败原因带 `traceId?`、`max-tokens` 带 `maxTokens?`；`SESSION_FORMAT_VERSION` 仍 4 | `VD-030-040-04` |
| **Cordis 4.2.2-alpha.3：关联服务键 `.` → `:`** | `remote.<ns>`→`remote:<ns>`、`connection.authentication`→`connection:authentication`、`uiSession.<name>`→`uiSession:<name>`；改 `inject`/`ctx.inject/get/set/provide/isolate/intercept`/Loader `isolate`/`intercept`/`Service.tracker.associate`；**属性读 `ctx.<父>.<子>` 仍点号**；`.` 目前被静默归一（无警告照跑）——**临时兼容，后续 breaking 删除** | `VD-030-040-05` |
| **Cordis 监听器选项 / 作用域导出** | `ctx.on`/`ctx.once` 第三参是 `EventOptions` 对象，**boolean `true` 不再 prepend**（按普通顺序注册，tsc 报错）→ `{ prepend: true }`；`@deepseek-ai/dsh-agent` 删 `agentCarrier` → `@deepseek-ai/dsh-scope` 的 `scopeTarget(agent, agent)`；`@deepseek-ai/dsh-subagent` 删 `parentAgentOptionsForDelegation` | `VD-030-040-06` |
| **`workflow` / `ralph` 整族移除** | 模型可见工具少 `ralph`、`workflow`；删包 `dsh-workflow`、`dsh-workflow-ptc`、`dsh-tool-workflow`、`dsh-tool-ralph`、`dsh-experimental-ralph-bundle`、`dsh-client-ui-workflow-run`；缝 `ctx.workflowEngine` 消失；打开 profile **自动移除**退役 ralph bundle；旧会话仍可读但无 workflow run 卡 | `VD-030-040-07` |
| **执行主机策略改名 + 授权反转** | `dsh-tool-exec-host` → **`dsh-exec-host-policy`**（id `exec-host-policy`）；`ctx.toolExecHosts` → **`ctx.execHostPolicy`**；投影 `toolExecHost`→`execHostPolicy`；错误码 `EXEC_HOST_SELECTION_INVALID` / `WORKTREE_HOST_UNSUPPORTED`；**每会话有允许主机列表，默认仅本机**，越界 **`HOST_NOT_ALLOWED`**；`allowHostSwitch` 删除；旧会话曾选远端主机的在新会话继续；Execution Host bundle 改 host workspaces 并需 `workspaces` 设置 | `VD-030-040-08` |
| **Workspace / Schedule 存储域 v3** | workspace 拥有 environment（列 directories），**`Workspace.path` / `status()` 删**；schedule 用 **`workspaceId`** 命名 workspace；**旧版拒绝读被重写文件**；`workspace/follow`/`IWorkspaces`/UI 注入面带 environment（baseline+increment）；新包 `dsh-session-environment`；worktree 选项与 `forgePanel` 相关 Remote → `worktreeUi` / `dsh-client-ui-worktree` | `VD-030-040-09` |
| **Agent / Subagent 面** | 工厂合并为 `AgentFactory.start(ownerCtx, request)`；`ctx.agents.register` 删 → 测试用 `registerTestAgent`；`create` 传 seed/parentSource 等 → `AGENT_INVALID_OPTIONS`；**`agent/request-error` → `agent/request-finish`**（`reason: FinishReason`、`config: LlmCallConfig`；删 `RequestErrorAction`）；子代理去 `outputSchema`，返回最终 assistant 输出 | `VD-030-040-10` |
| **辅助模型 `@deepseek-ai/dsh-auxiliary-model`** | 新 core 缝 `ctx.auxiliaryModel`；标题/Timeline/翻译默认改走 DeepSeek Flash（账号→API key→主模型，**改变内容去向与计费**）；标题/Timeline 改 `auxiliary-model-session-title`/`-timeline-report` 的 `config.model`/`config.reasoningEffort`；翻译 provider → **`llm`**、`llmTimeoutMs`/`llmMaxOutputTokens`、`LlmTranslationSpec`；**退役字段令插件校验失败不启动** | `VD-030-040-11` |
| **工具注册表选择器退役** | 删 `@deepseek-ai/dsh-agent-tool-presentation`；`config.mode: native` → `dsh-tool-registry-native`（行 ID `tool-registry-native`）、`ptc` → `dsh-tool-registry-ptc`；删 `config.mode` 与选择器行；症状：预设消失 / `never started` / `waiting for ptcRuntime` | `VD-030-040-12` |
| **其余指南批（17 篇）** | `session/page` Remote 删 → `session/events`；`session.fork` 去 `origin`、只在已存事件处切、`parentSource.continuation`；pi-ai 1.10/1.11 共删 96 条模型 + 图默认 2000px；`compaction-basic` 拒 `compactionRetries`、`retainTail`、`minSummaryTokens`；`credentials` 启动必需；CUA `relative`→`normalized`、系统输入默认开放；`SessionPersistence` 两个删除抽象成员；`JobRegistry.detach()` + `'detached'`；`newFilePreview` 失效；`chat-session-stats` 删 legacy | `VD-030-040-13` |
| **客户端 / 数据面** | primitives **+4 / −0**（`FailureNotice`、`useRetryNotice`、`useRetryMenu`、`type MenuRetry`）；DOM 锚 `711/761/897/903` → **`578/629/861/866`**（`.detailSections` CSS `:1604`→`:1739`，仍 flex；组件/CSS 大规模重构）；工具目录包行 39→37；包 **452 → 450**（+6/−8） | `VD-030-040-14` |
| **明确零 diff 面** | 闸门（第 18 个连续同 blob）/ `SESSION_FORMAT_VERSION`(4，`:93`) / `engines.node` 值 / `llm/error.ts` / `settings/src/index.ts` / `ctx.root` 形态；`vendor/` **不再是纯版本串**（cordis src 6 文件 +58/−36 即上三项行为变更） | `VD-030-040-01` / `-14` |

**指南目录名 ≠ 落地版本（本车是极端例）**：新增 36 篇全在 alpha.1 落地，却分挂 `v0.3.0-rc.2/`(7)、`v0.3.0-rc.3/`(5)、`v0.3.0-rc.4/`(13)、`v0.4.0-alpha.1/`(11) 四个目录；删除 `v0.2.3-alpha.4/exec-host-ssh-node-runtime/` 三件套。同一两目录（rc.2/rc.3/rc.4）里 rc.5 时并无这些指南——**「指南挂在哪个版本目录」与「变更在哪一车落地」再次完全脱钩**。

---

## 三十七、0.4.0-alpha.2 接缝速查（2026-12-27）

> 来源：`dsh-v0.4.0-alpha.1 → dsh-v0.4.0-alpha.2`（`22f5e5ba5fe4990824a6d5101e75d752763d9ac0`，2026-12-26 12:53:28 +08）。**0.4.0 线内功能面大车**：2447 files / +54553 / −39509；缝 141→148、槽 160→161、11 event SHA 换值、包 450→457、指南 318→333（+15）。闸门 blob `2e4ca5736a77` 第 **19** 个连续、会话格式 4、Node 地板不变；上界保持 `<0.5.0-0`，枚举式 `engines.dsh` 补 `0.4.0-alpha.2`。

> **本节只做「接缝 → 一句判据 → 卡片」的速查。** 完整因果、迁移样例与行号锚点一律在主位 `dsh-plugin-peer-adapt/references/version-delta-ledger.md` 的 VD 卡里（行号是消耗品）。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **⚠ Timer 服务键 `timer` → `std:timer`** | 读服务改 **`ctx.std.timer`**（或 `ctx.get('std:timer')`），`ctx.timer` 已不存在；`inject`/`ctx.inject()`/`@Inject()`/`ctx.get/provide/isolate/intercept` 里的 `'timer'` 全换 `'std:timer'`；`ctx.timeout/interval/throttle/debounce/setTimeout/setInterval` 仍在 `ctx` 上但须 inject `std:timer`；Loader 行 `id` 可留 `timer`；症状：升级后插件不激活、`ctx.timer` undefined | VD-030-040-15 |
| **Cordis 4.2.2-alpha.4 加性 API** | `ctx.std`（`Namespace<this,'std'>`）、`ctx.reflect.namespace(name)`（`ctx[name].*` 映射 `name:*` 服务，返回 disposer）、`ctx.fiber.signal`（开始卸载时 abort 的 AbortSignal）、`ctx.fiber.task(cb)`（活动任务，卸载等 settle；非运行态抛 `CordisError('INACTIVE_EFFECT')`）；vendor 全族 `*-alpha.4` | VD-030-040-15 |
| **Forge 拆六子服务** | `ctx.forge.status`（`watch`/`watchBrief`/`latest`/`refresh`/`expectChange`/`fetchChecks`）、`.actions`（`markReady`/`merge`/`changeState`/`setAutoMerge`/`updateBranch`/`rerunChecks`/`requestReviews`/`reviewerCandidates`）、`.code`（`diff`/`fileText`/`fileUrl`/`mergeBase`/`commits`/`compare`）、`.review`（**`read`←`readReview`、`write`←`writeReview`、`submit`←`submitReview`**、`viewedFiles`、`setViewed`）、`.discussion`（`readDescription`/`readActivity`/`addComment`）、`.viewer`（**`sources`←`viewerSources`、`list`←`listForViewer`、`count`←`countForViewer`**）；`register`/`describe`/URL 映射/`findByHead`/`readiness` 仍在 `ctx.forge`；子键须 `inject`（如 `['forge','forge:status','forge:review']`）否则读取即抛；`ForgeProvider` 成员同名六组，`this` 是组对象 | VD-030-040-16 |
| **`findByHead` resolve 化 + 新错误码** | `ctx.forge.findByHead` 与 `ForgeProvider.findByHead` 对未服务 host/拒绝/超时/不可读答案**不再 reject，resolve `ForgeFailure {code,message}`**（先判 `'code' in found`）；无 provider 抛 `ForgeError` **`FORGE_PROVIDER_UNAVAILABLE`**；参数被拒 **`FORGE_INVALID_ARGUMENT`** | VD-030-040-16 |
| **新缝 `ctx.sessionSearch` + 两新包** | `@deepseek-ai/dsh-session-search` + `dsh-session-search-sqlite`；base/Web bundle 带 `session-search-sqlite` 行；读 profile Session 持久化（含默认 JSONL），缓存 `<DSH home>/cache/session-search/`，子串匹配（case folding 后）；`session-query-sqlite.openAt` 不再影响搜索；`docs/tool-catalog.md` 的 `tool-session-query` 行 Requires 增 `ctx.sessionSearch` | VD-030-040-17 |
| **模型搜索工具参数换血** | `session_search`/`session_event_search` **删** `availability`、`event_types`、`event_surfaces`、`surfaces`；**加 `fields`**（titles / user prompts / responses / thinking / tool calls / tool results） | VD-030-040-17 |
| **Remote：删 `session/search` → `session/searchStream`** | `ctx.remote.session.search({query})` 失败；改迭代 `ctx.remote.session.searchStream({ query, archived: 'include' }, signal)`，收 `matches` 帧的 `items`，从最后 `done` 帧读 `hasMore`/`available`/`complete`；remote-access role 的 `global` 与 `session` 两处把 `session/search` 换 **`session/searchStream`** | VD-030-040-17 |
| **PTC 收敛到 `scoped-repl`** | `@deepseek-ai/dsh-ptc-runtime-node` 删 `executionMode`/`scriptPersistence`/`replScoped`（非默认值校验拒）与子路径 `./configuration`、`resolvePersistentExecution`；状态保持看 `PtcRunRequest.stateOwner`（常驻传 Agent，512 MiB heap；一次性/嵌套不传→临时进程）；`per-call` 顶层 `return`、`vm-script`、`_`/`_error` 不再可用；`CuaAccess.ptcConfiguration()` 去 `writable`、`enablePersistentPtc()` 不再改 profile | VD-030-040-18 |
| **`ctx.agentLoop.create` 删 → `ctx.agents.create()`** | `inject` 加 `agents`（`dsh-agent-loop` 仍要挂载）；`ctx.agents.create({ sessionId: id, agentOptions: options, meta })` 返回 handle，取 `handle.agent`；`dispose()` 后 `ctx.agents.get(id)` 为 `undefined` | VD-030-040-19 |
| **Workspace Files 显式 `WorkspaceLocation`** | 六 RPC（`read`/`readBytes`/`stat`/`changes`/`list`/`search`）改 `(sessionId, { path, hostId? }, ...)`，`path` 必须绝对（`readBytes` 相对时 `options.baseFile` 也绝对）；`WorkspaceFileScope` 删 `workspaceRoot` 改 `roots: {host, rootDir}[]`；`sessionFileAddress`/`fileAddressFor` 收 `hostId`（`?host=`）；`ContextMenuTargetMap` 远端带 `hostId`；`officeKit.render`/`officePreview.open` 拒绝相对路径（`gateway/bad-request`），remote-only → `document-render/failed`(`unavailable`) / `workspace-file/host-not-authorized` | VD-030-040-20 |
| **`workspace/session-stop` 改 `{ sessionIds }`** | 负载 `SessionActivityRequest {sessionId}` → **`SessionStopRequest {sessionIds}`**；归档派单元素，永久删除取写锁前派全集（根优先）、等最多 `deleteReleaseTimeoutMs`；监听方逐 id 停工作并释放 Agent handle；job kill 理由 `session archived` → **`session stopped`** | VD-030-040-20 |
| **Subagent fork / Team** | 本地 fork（`provider:'fork'`）继承到 `startActivation()` 时全部已录事件（排除进行中 step，可含 queued input，子不处理）；用 `session.inheritedEventCount` 定位；继承到带预设的 `turn/start` 后 `ctx.agentPresets.select()` 报 **`agent-preset/locked`** → 要自己的预设改 `provider:'spawn'`。Team：模型菜单开关写 `agent-team.defaultEnabled` 作为新 root Session 默认（重启保持）；`TeamService.Config(raw).defaultEnabled` 是活引用（`.get()`）；类型用 `ReturnType<typeof TeamService.Config>` 或 `@deepseek-ai/dsh-agent-team` 的 `Config` | VD-030-040-21 |
| **Web 组合拆包 + 滚动标记** | `dsh-client-ui-commands` 不再提供 `ctx.commandUi`（定义在 `@deepseek-ai/dsh-client-commands/client`）→ 自定义组合加 `id: client-commands` 行在 `ui-commands` **之前**（两行都留）；`popupFor(scope)` 只留 `dismiss()`。`dsh-client-ui-input-trigger` 不再提供 `inputTriggers` → 并列 `@deepseek-ai/dsh-client-input-trigger`，值导入改 `/client`。`data-conversation-overscroll`/`data-conversation-scroll-anchor` 只对 scrollport（`closest('[data-conversation-scroll]')`）生效；**`data-conversation-composer-overlay` 删除** → View 根元素 CSS `z-index:1; flex:1 1 0; min-height:0; margin-block:1px calc(-1*var(--dsh-composer-height,152px)); overflow:hidden` 并去 `height:100%` | VD-030-040-22 |
| **CUA 预构建 helper / compaction 触发** | CUA：macOS/Windows provider 加载构建期 helper，`buildTimeoutMs`/`sourceSigning` 被忽略；`@deepseek-ai/dsh-cua/native-build` 删 `buildNativeExecutable`；macOS 用 `DSH_CUA_SIGNING_IDENTITY`/`DSH_CUA_SIGNING_KEYCHAIN`；源码 checkout `pnpm run build:artifacts` 或 `pnpm run build:native-cua`；WSL 挂 Windows 给 `helperPath`。compaction：触发点 `floor(min(W×thresholdRatio, W − headroomTokens))`（不扣输出上限），默认 **0.9 / 32768**；`maxTokens` 默认 65536；摘要留不够 `minSummaryTokens` → `step compaction failed: compaction-basic: …` 跳过该模型，切模型 `MODEL_SWITCH_COMPACTION_FAILED`；`headroomTokens < 21846` 需 `maxTokens`/`minSummaryTokens` ≤ 3/4 headroom；保旧：`thresholdRatio:0.8` + `headroomTokens:321536` + `maxTokens:65536` | VD-030-040-23 |
| **能力缝 141 → 148（+7 / −0）** | +`ctx.forge.actions`、`ctx.forge.code`、`ctx.forge.discussion`、`ctx.forge.review`、`ctx.forge.status`、`ctx.forge.viewer`（`service`，owner `experimental-forge`）、+`ctx.sessionSearch`（`seam`，owner `session-search`）；`ctx.forge` 与 `ctx.sessionQuery` 仍在 | VD-030-040-17 + VD-030-040-24 |
| **槽 160 → 161（+1 / −0）** | +`conversation.input.reference.icon`（**keyed / session**，draft reference 图标，key = source 名；ownerProps `reference`/`size`/`className`；`conversation.composer.bar` 的入口挂载时声明；open key 域无占用、replaceRisk none）。非计数：`shell.overlay` occupant 增 `client-ui-plugin-recommendations FailureToast id 'plugin-recommendations.failure'`；`sidebar.workspaces` ownerProps 增 `collapsed: boolean` | VD-030-040-24 |
| **持久化 66 → 66（11 SHA 换值）** | `agent/inbox/spliced`、`assistant/attempt`、`assistant/message`、`compaction/summary`、`developer/message`、`session/title-llm-request`、`system/message`、`team/message/queued`、`tool/ptc-dispatch`、`tool/result`、`user/message`；事件名集合与 payload 字段文字不变，只 SHA 与共享类型 SHA 变 | VD-030-040-24 |
| **包 450 → 457（+7 / −0）** | `@deepseek-ai/dsh-client-commands`、`dsh-client-input-trigger`、`dsh-session-search`、`dsh-session-search-sqlite`、`dsh-typert-api-extractor`、`dsh-util-text-detection`、`dsh-util-text-secrets`；sync 窄口径 441→448 | VD-030-040-24 |
| **明确零 diff 面** | 闸门（第 19 连续）/ `SESSION_FORMAT_VERSION` 4（`:93`）/ `engines.node` / `llm/error.ts` / `settings` / `locale` / `primitives`（224）/ `PluginManagerPage` DOM 锚 `578/629/861/866` / `skill` 缝 / `ctx.root` 仍 symbol-only | VD-030-040-24 |

**指南目录名 ≠ 落地版本**：新增 15 篇中 `v0.4.0-alpha.1/compaction-pressure-trigger` 挂在**上一车目录**而落地在本车（第八例起）；其余 14 篇在 `v0.4.0-alpha.2/` 目录。

---

## 三十八、0.4.0-alpha.3 接缝速查（2026-12-27）

> 来源：`dsh-v0.4.0-alpha.2 → dsh-v0.4.0-alpha.3`（`aea4633933c8dbe57e6f1dec92d368e28f117ce4`，2026-12-26 22:19:40 +08，PR #11249）。**类型面收口 + 内部性能/CSS 重构车**：805 files / +5259 / −1902；缝 148→147（−`ctx.config` 表行）、指南 333→335（+2）、槽 161、持久化、primitives、errors、settings、locale、工具目录、DOM 锚、包 457→457、vendor 全部零 diff；闸门 blob `2e4ca5736a77` 第 **20** 个连续、会话格式 4。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **🔴 LLM 类型 map 声明改 `@deepseek-ai/dsh-llm/types`** | `MessageSourceMap`/`ContentBlockMap`/`FinishReasonMap`/`ModelModalityMap` 的 `declare module '@deepseek-ai/dsh-llm'` → **`'@deepseek-ai/dsh-llm/types'`**，配 `import type {} from '@deepseek-ai/dsh-llm/types'`；同一编译混用两模块名可能**静默丢一组声明** → `Type '"my-plugin"' is not assignable to type 'MessageSource'`；仅类型检查变化，运行时/日志/导出不变，已编译插件无需重建；Host 从包根导入 `createUserMessage` 不改 | VD-030-040-25 |
| **🟡 transcript 宽度变量在消息列被重置** | Chat 消息列重置 `--dsh-chat-content-width` 与 `--dsh-composer-card-max-width`；`conversation.chat.node` 等列内渲染器 `var()` 取 fallback、无 fallback 声明被丢 → 宽度改 **`100%`**，气泡 cap 改 `min(var(--dsh-chat-bubble-max-width, calc(748px * 0.702)), 82%)`；composer/dock/hero/`conversation.chat.aside`/其它 View 不受影响。**指南挂 `v0.4.0-alpha.2/transcript-width-variables`、本车落地** | VD-030-040-26 |
| **🟡 缝表 −`ctx.config`（非 API 删除）** | 148 → 147；`ctx.config: SyncedConfigService` 声明从 `packages/client/config/src/types.ts` 挪到 `src/client/index.ts`，仍由 `client-modules` 提供，调用方无需改 | VD-030-040-27 |
| **⚪ 其余** | transcript restyle 性能基准、`client/modules/boot-graph.ts` 内部模块、`ui-primitives/input-modality.ts`（未进导出面）、`verify-cordis-context-isolation.ts` 内部闸、tsconfig 调整、`compaction-basic/summarizer.ts` 小改、`typert/protocol` 补 `ctx.typert`/`ctx.invocation` 类型——**无公开契约动作** | VD-030-040-27 |
| **明确零 diff 面** | 闸门（第 20 连续）/ 会话格式 4（`:93`，文件 blob 变仅因 import 改 `/types`）/ `engines.node` / `llm/error.ts` / `settings` / `locale` / `primitives` / DOM 锚 / `tool-catalog` / `vendor`（仍 `*-alpha.4`） | VD-030-040-27 |

---

## 三十九、0.4.0-rc.1 接缝速查（2026-12-27）——**零动作车**

> 来源：`dsh-v0.4.0-alpha.3 → dsh-v0.4.0-rc.1`（`a27af8b2726eccfcbdbffc1c79b5100248bb81bc`，2026-12-26 23:42:48 +08，PR #11261）。477 files / +494 / −486：**473 个 `package.json` 只改 `version` 行**（→ `0.4.0-rc.1`）+ 4 个 `ui-settings-models` 8 语欢迎语文案/测试/快照（去「0.2 版本」硬编码）；**vendor 18 包从 `*-alpha.4` 转正稳定线**（cordis `4.2.2-alpha.4` → **`4.3.0`**、cosmokit `1.11.0`、schemastery `3.21.0`、timer `1.4.0`、http `1.7.0`、loader 等 `1.3.0`、element `0.4.0`、fetch-file `1.1.0`、im 六包 `4.1.0`/`5.1.0`），**`vendor/**/src` 零文件改动**。**全部受监视面零事实 diff**：闸门 blob `2e4ca5736a77` 第 **21** 个连续、会话格式 4、Node 地板、缝 147、槽 161、持久化 66、primitives、错误码 54、settings、locale、DOM 锚、工具目录 37、skill 缝、指南 335、包 457→457。上界 `<0.5.0-0` 保持，枚举式 `engines.dsh` 补 `0.4.0-rc.1`。**没有需要插件作者动手的变更。** npm（2026-12-27 实测）：`next`=0.4.0-rc.1、`alpha`=0.4.0-alpha.3、`latest`=0.3.0-rc.5。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **零事实 diff（16 面）** | 闸门 / 会话格式 / 错误码 / 缝 / 槽 / 持久化 / 设置 / DOM 锚 / locale / primitives / engines.node / 包结构 / 指南 / 工具目录 / `ctx.root` / skill 缝——全部与 alpha.3 相同；无需改任何插件代码 | VD-030-040-28 |
| **vendor 转正（仅版本串）** | 18 个 `package.json` 各只改 `version`：cordis `4.3.0` 等；源码 0 行改动，不引入新行为 | VD-030-040-29 |
| **枚举式 `engines.dsh`** | 补 `0.4.0-rc.1` 一行（0.4.0 线各 tag：alpha.1 / alpha.2 / alpha.3 / rc.1） | VD-030-040-29 |

---

## 四十、0.4.0-rc.2 接缝速查（2026-12-30）——**POSIX 新文件默认 `0644`**

> 来源：`dsh-v0.4.0-rc.1 → dsh-v0.4.0-rc.2`（`29eacede0b60be1d4943f53ab40854d55a207ffd`，npm 2026-12-29 19:51:58 +08）。587 files / +2868 / −742。**受监视 16 面只有 `guides` 真变（+1，335→336）**；`engines` 仅 blob 变（值 `^24.22.3 || >=26.13.1` 不变）。其余 14 面零 diff：闸门 blob `2e4ca5736a77` 第 **22** 连续、会话格式 4（`:93`）、缝 147、槽 161、event 66（SHA 全不变）、primitives 224、errors 54、settings、locale、DOM 锚 578/629/861/866、工具目录、skill 缝、包 457（0/0）、vendor 零 diff（`4.3.0` 稳定线）。npm 2026-12-30：`latest`=`next`=0.4.0-rc.2、`alpha`=0.4.1-alpha.1。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **🟡 POSIX 新建文本文件默认 `0644`**（原 `0600`） | `write`、`apply_patch`（Add File）、`ctx.fs.writeText` 创建新文件请求 mode **`0644`**；替换已有文件保留原 rwx 位；`umask 022` 时同机可读 → 敏感文件改 `umask 077` 启动或放 `mkdir -m 700` 私有目录；指南 `v0.4.0-rc.2/new-text-file-permissions` | VD-030-040-30 |
| **🟢 枚举式 `engines.dsh`** | 补 `0.4.0-rc.2` 一行（0.4.0 线各 tag）；区间 `<0.5.0-0` 保持 | VD-030-040-30 |
| **明确零 diff 面** | 闸门（第 22 连续）/ 会话格式 4 / `engines.node` 值 / `llm/error.ts` / 缝 147 / 槽 161 / 持久化 66 / primitives 224 / settings / locale / DOM 锚 / 工具目录 / skill 缝 / 包 457 / vendor 零 diff | VD-030-040-30 |

---

## 四十一、0.4.1-alpha.1 接缝速查（2026-12-30）——**0.4.1 线开线车：作者面向断裂回归**

> 来源：`dsh-v0.4.0-rc.2 → dsh-v0.4.1-alpha.1`（`c66d0951286d8351e85186dc50d660ae2703ba4c`，npm 2026-12-29 21:36:14 +08）。3996 files / +64766 / −27442（官方 tarball 快照仓 diff）。**16 面中 8 面真变**：槽 161→**163**（+`permission.confirmation.content`、+`tool.call.annotation`）、primitives 224→**229**（+5 导出）、缝 147→**149**（+`cuaTools`、+`deepseekAccountNotifications`）、包 457→**460**（+`deepseek-account-notifications`/`tool-cua`/`shell-local`）、指南 336→**353**（+17）、`tool-catalog.md` 变、`settings`/`cordis-root` blob-only（事实未变）。零 diff：闸门 `2e4ca5736a77` 第 **23** 连续、会话格式 4（`:93`）、errors 54、persistence 66（SHA 全不变）、DOM 锚 578/629/861/866、locale、skill 缝、`engines.node` 值。vendor `4.3.0`→**`4.3.1-alpha.1`** 家族（61 files / +266 / −223，cordis src 实改）。npm 2026-12-30：`alpha`=0.4.1-alpha.1、`latest`=`next`=0.4.0-rc.2。

| 接缝 | 判据（一句就够） | VD id |
|---|---|---|
| **🔴 新槽 ×2** | `permission.confirmation.content`（权限确认内容位）、`tool.call.annotation`（工具调用注解位）；旧槽零删改 | VD-030-041-01 |
| **🔴 primitives 导出 +5** | `DisclosureAccessoryProvider`、`DisclosureAccessoryProviderProps`、`PermissionIconAutoReviewOffMedium`、`PermissionIconAutoReviewOffRegular`、`RiskConfirmationRemember` | VD-030-041-01 |
| **🟡 新缝 ×2** | `ctx.cuaTools`、`ctx.deepseekAccountNotifications`；缝表 147→149；三新包同步（见下） | VD-030-041-01 |
| **🟡 包 +3** | `@deepseek-ai/dsh-deepseek-account-notifications`（`account/deepseek-account-notifications`）、`@deepseek-ai/dsh-tool-cua`（`computer-use/tool-cua`）、`@deepseek-ai/dsh-shell-local`（`shell/shell-local`）；口径 457→460 | VD-030-041-01 |
| **🔴 Cordis `4.3.1-alpha.1` fiber 生命周期** | `CordisError`→`FiberError`（跨 copy 用 `FiberError.is`）；`INACTIVE_EFFECT` 拆 **`NOT_LIVE`**/`DISPOSED`（不发 `PENDING`）；`fiber.uid`→**`fiber.id`**、`assertActive()`→**`assertLive()`**、`fiber.uid===null`→`fiber.isDisposed`、`runtime.fibers` 变 **`Set`**（`.size`）；bail/serial 首 listener 返 `false` 即停、`isBailed` 删→`!isNullable`（@deepseek-ai/cosmokit）；live 时取得的 fiber signal 进 `UNLOADING` **同步 abort**（原延迟一 microtask），abort listener 不得改 fiber 状态 | VD-030-041-02 |
| **🔴 `agentPresets.recompose` → `select`** | Host 服务不再暴露 `recompose`；改 `await ctx.agentPresets.select(agent, id)` 返回 preset id；`select` 串行化+检查锁定+记 `agent-preset/selected`（勿再手 append）；运行中/已记录预设启动的 turn 抛 `agent-preset/locked`；建 Agent 仍 `mount(agentCtx,id)` | VD-030-041-03 |
| **🔴 原生 CUA 改 preset opt-in** | 只有挂 `@deepseek-ai/dsh-tool-cua` 的 preset 才拿到原生 CUA 工具/指令/可选 `computer-use` skill；Minimal 默认无 `cua_run_code`，Chat/Minimal 省略该插件；自定义 preset 与保存的 built-in 插件清单须显式补行 | VD-030-041-04 |
| **🔴 默认会话模式改 `ptc`；Creator 移除** | Web/Desktop 默认 Agent Mode（程序化工具调用 `ptc`），`sdk-preset`/headless 同；`standard`→Legacy 默认禁用、`minimal` 隐藏、内置 `cordis` Creator 移除；Web/Desktop 保存的 Standard/Minimal/Creator 默认改选 Agent；存量 Standard/Creator 会话与定时任务走 Legacy、Minimal 保持；`cordis` 无自定义时解析到 `standard` | VD-030-041-05 |
| **🔴 `writeText`/`writeBytes` 第三参必填 `FsWriteOptions`** | 原可选 guard → 必填 `{ createMode, expected? }`；缺省/裸 guard 报 `FS_INVALID_ARGUMENT`；旧文本 0o644/字节 0o600 改成显式 `createMode`；POSIX `writeBytes` 也遵守 umask；远端 SSH helper 升 **protocol 4** + 更新 `helperHash`，exec host **protocol 2.0**（默认 `daemon-2.js`，覆写 `daemonPath` 按主版本分路径） | VD-030-041-06 |
| **🔴 `SessionSnapshot.pendingSubmissions` → `inbox`** | `SessionSnapshot.inbox: InboxDisplay`（`queue`/`admitting`/`steering`/`hasUnsettled`）取代 `pendingSubmissions`；`PendingSubmissionPlacement` 去 `'transcript'`；`SessionProjectionMap` 增 `admitting`；`ChatFlowOwnerProps` 增必填 `admittingInputs`（在 `RunningStatus` 与空开头 Turn 控件之前渲染）；测试夹具改 `inbox: EMPTY_INBOX_DISPLAY` | VD-030-041-07 |
| **🔴 本地 shell 共享 peer** | `dsh-bash-local`/`dsh-pwsh-local` 需 peer **`dsh-shell-local`**（同版本）；executor 需 `dsh-timeout`/`dsh-error`；删 `assertServiceableBashConfig`/`assertServiceablePwshConfig` → `ctx.shell.resolve(request)`；无效配置抛 `LocalShellError` / 工具 `LOCAL_SHELL_INVALID_CONFIG`、`LOCAL_SHELL_INVALID_REQUEST`；`onExpiry:'kill'` 语义按谁先取消定 `timedOut`/`aborted` | VD-030-041-08 |
| **🔴 DeepSeek 账号服务收敛** | `ctx.deepseekAccount` 删 `resolveRequestCredential`（→`ctx.deepseekAuth.authorize({accepts:['account'],consumer,billing,destination})`）、`openChatHistoryExport`（→`dsh-deepseek-chat-import` 自发）、`getNotifications`/`getNotificationContent`/`reportNotificationEvent`（→`ctx.deepseekAccountNotifications` 同名方法，浏览器 `remote.accountNotifications` + inject `remote:accountNotifications`）；类型搬家；`deepseekAuth` 增 `registerSource()`/`deepseek-auth/sources-changed` | VD-030-041-09 |
| **🟡 Auto 模式按 response 整体 review** | Web/headless Auto 用户、读 Auto 错误码/结果文本的脚本：一个 response 的全部工具调用一起判（`run_code` 按一个调用审），全安全默认跳过、任一 deny 全 response 不跑、denial 终局、仅 review 失败才问用户、移除 review 插件时 Session 移到 Workspace write | VD-030-041-10 |
| **🟡 浏览器 unary Remote 二进制改 `Blob`** | 浏览器侧 unary Remote 结果（含嵌套字段、`workspaceFiles.readBytes`）、文档预览 `content.kind==='bytes'` 的 `content.data` 由 `Uint8Array` 改 **`Blob`**；Host 仍 `Uint8Array`；请求参数/multipart 线格式不变 | VD-030-041-11 |
| **🟡 pi-ai 1.12.0 目录收缩** | 删 22 个内置 chat 模型、11 个降容量、1 个 OpenCode 变 text-only；存量 `modelOverrides` 遇缺失 entry 报错，新 override 这些 ID 被拒；bedrock 每模型留一个地理前缀条目 | VD-030-041-12 |
| **🟡 Schedule 清理失败拆开** | `SourceErrorCode` 去 `SOURCE_DISPOSAL_FAILED`；storage 与 Session controller 清理失败由 Cordis 分别报 | VD-030-041-13 |
| **🟡 侧栏纯文本预览走 Code viewer** | 普通文本/源码文件统一 Code viewer；viewer 缺失/加载/挂载失败显示错误；移除内置 Plain text 选项 | VD-030-041-14 |
| **🟡 `IWorkspaces` 增 `insideInstallationDirectory`** | 安装版 Windows desktop 的 `desktop` profile 设 `installationDirectory`；`IWorkspaces` 增必填 `insideInstallationDirectory(path)`、`create` 收 `WorkspaceCreateRequest`、`updateEnvironment` 第三参 `{ acceptInstallationDirectory }`；`workspace/create` / `workspace/updateEnvironment` 拒安装目录内路径（新错 `workspace/installation-directory`），除非 `acceptInstallationDirectory: true` | VD-030-041-15 |
| **🟢 枚举式 `engines.dsh` / 上界** | 补 `0.4.1-alpha.1`；0.4.0 线区间 `<0.5.0-0` 天然覆盖，免改 | VD-030-041-01 |

---

## 四十二、0.4.1-alpha.2 接缝速查（2027-01-02）——**0.4.1 线内维护车：首个官方永久删除 API + primitives +3**

> 来源：`dsh-v0.4.1-alpha.1 → dsh-v0.4.1-alpha.2`（`361c7c02f1cdfd9afb63042cbbdf7f909d127754`，npm 2027-01-01 18:23:36 +08）。2033 files（tree 级）。闸门 blob 第 24 连续、会话格式 4、缝 149/槽 163 不变。

| 接缝 | 前后值与影响 | VD 卡 |
|---|---|---|
| **🔴 `IWorkspaces` 增 `deleteSession`** | Client 侧永久删除会话正式有宿主 API：`deleteSession(sessionId)` resolve 被删列表、失败 reject `WorkspaceSessionDeleteError`；`WorkspaceSnapshot`/`WorkspaceBaseline` 增必填 `capabilities`（`sessionDelete`）与 `deletingSessionIds`——实现者/构造值/测试替身 TS 拒收直至补齐；只读 `list` 的客户端免改 | VD-030-041-16 |
| **🟢 primitives 导出 +3** | `webImagePreviews`、`WebSourceImageView`、`WebImagePreview`（WebBlock 图片预览族；229→232，加性零删）——存量 import 免改 | VD-030-041-17 |
| **🟡 Cordis 8 篇族（`4.3.1-alpha.3`）** | class 改 effect 构造 + `isConstructor` 移除；`Plugin`→`Component`；fiber thenable（`settle`/`snapshot`）+ 精确 reject；`ctx.get` 去 `strict` 改可见性；listener 注册返 `Disposable<void>`；注册表迁 symbol keys（旧名 deprecated）；`fiber.inject`→`setInject()` | VD-030-041-18 |
| **🟡 `api-session/removed` 语义** | 改「会话对客户端已不存在」；storage 持有的 released 会话以 `api-session/added` 重列——监听者按新语义对账 | VD-030-041-19 |
| **🟡 MCP instructions 超限截断** | 超 `maxInstructionBytes` 截断（原失败连接）；`MCP_INSTRUCTIONS_TOO_LARGE` 移除（errors 监视面外，指南级核对） | VD-030-041-19 |
| **🟡 web_search 图搜** | 增 `type: web\|image` + `image` 参数（tool-catalog 3056→3094 行） | VD-030-041-19 |
| **🟢 包 +1 `dsh-file-lock`** | `packages/util/file-lock`：跨进程互斥（POSIX flock / Windows named semaphore，holder 退出内核释放）；内部包路径禁 import 纪律不变 | VD-030-041-19 |
| **🟢 枚举式 `engines.dsh` / 上界** | 补 `0.4.1-alpha.2`；区间 `<0.5.0-0` 天然覆盖，免改 | VD-030-041-01 |
