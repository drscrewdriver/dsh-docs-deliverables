# DSH 0.3.0-rc.3 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.3.0-rc.3`（`181d6850adc0aee018af2e4d66def7f42f23e3be`，2026-12-16 14:24:43 +08，PR #10635 `fix/app-cast-macos-parent`）
> **npm 状态（2026-12-16 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.3**、`next` = **0.3.0-rc.3**、`alpha` = `0.3.0-alpha.1`——稳定通道仍在 0.3.0 预发布线，本轮只前进一车
> **性质**: 0.3.0 线第四个 tag、**Computer Use 收口车**——两件事同时落地：① **应用投屏叠加层**（新缝 `ctx.appCastOverlays` + 新 keyed 槽 `app-cast.overlay`，"各插件在预览上画自己的东西"）② **阻塞式提问/审批的宿主级超时**（`timeoutMs` / `watchTimeout` / `holdTimeout` / `approvalTimeoutMs`，"无人值守的审批不再永久卡住轮次"）。同时把 rc.2 刚立的两个默认值**翻转**：`ui-cua.enabled` **false → true**、CUA provider `offerSkill` **false → true**；并收紧内置 `chat` preset 的工具面（白名单 `web_search`/`web_fetch` + 工作目录行可选）。**装载判据、会话格式、Node 地板、工具目录、primitives 导出面、设置核心、locale、持久化事实全部零 diff**。
> **统计**: 可漂移的数值（commits / files / ±行）一律不在此复述——主位 见 `plugin-framework/v0.3.0-migration.md` §二十 20.1。本节只留两条不漂的判断：rc.2→rc.3 是**单提交 squash merge**（提交标题 `fix(app-cast): parent the macOS preview window`）；**不要用文件数判「这车很大」**，实质改动集中在 `packages/computer-use/*` 与 `packages/client/*`。

---

## 关键事实

| 面 | rc.2 → 0.3.0-rc.3 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`，第 **15** 个连续同 blob tag） |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts`，文件零 diff）；`SessionOrigin` 仍三变体 |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1`（`package.json` 只改 `version` 行；闸门/地板两项「文件变了但事实没变」需分开看） |
| `docs/capability-seams.md` | **+1 缝**（139 → **140** 表格行）：新增 `ctx.appCastOverlays`（`seam`，owner `app-cast`，消费方 `cua-animations`）；既有缝零删改名 |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **key +1 / −0**（151 → **152**）：`app-cast.overlay`（keyed/**root**，`keyDomain` 开放、已占 key `cua-pointer`，`declaredBy` = `shell.overlay` 的 children，`replaceRisk: shadows-shipped-ui`）；既有槽零删 |
| 包结构 `packages/**/package.json` | **净 0**（452 → **452**）：**零新增 / 零删除 / 零重命名**；三处 `tsconfig` 新增（`computer-use/cua-animations` 拆 host/client 双编译工程）不是新包 |
| `docs/upgrade-guide/` 主题 | **280 → 283**（+3）：`v0.3.0-rc.2/chat-tools/`、`v0.3.0-rc.2/computer-use-skill/`、`v0.3.0-rc.2/cua-default-enabled/`——**三篇全部挂在 rc.2 目录、落地在本车**（又一次证明「指南目录 ≠ 落地版本」） |
| `docs/config-catalog.md` | **catalog 条目 207 → 209**（+2）：`@deepseek-ai/dsh-tool-registry-native`（`Config.allow`）、`@deepseek-ai/dsh-working-directory-context`（`Config.required`，默认 `true`）；`@deepseek-ai/dsh-cua` 条目新增 `approvalTimeoutMs` 说明 |
| `packages/interaction/user-questions/src/types.ts` | **类型面断裂**：`AskUserQuestionRequestEvent` 从 `interface` 改**互斥联合**（`wait?` 或 `timeout` 二选一，两者不能并存）；新增 `QuestionTimeoutId`（Branded）、`QuestionTimeoutEvent`；新增 `question-deadline.ts` |
| `packages/client/ui-user-questions/src/client/contract/slots.ts` | `QuestionCardSnapshot` +`autoReject?:{remainingMs,hold}`（**宿主级**倒计时，与前端 `countdown` 独立）；`PendingQuestion` +`setAutoReject()`；`QuestionRejectionCode` 集合**不变**（`ASK_TIMED_OUT` 早已存在，本车只是宿主也用它） |
| `packages/client/ui-approval/src/client/contract/slots.ts` | `ApprovalCardInput` +`rejectCountdown?:{remainingMs,onClear}`（拒绝按钮倒计时；指针/焦点/按键请求 hold） |
| `packages/computer-use/cua/src/index.ts` | `ui-cua` 的 `enabled` schema **`default(false)` → `default(true)`**（`:637`，rc.2 在 `:615`）；`Config` +`approvalTimeoutMs: number \| false`（默认 30000）；`installCua` 传 `approvalTimeoutMs`/`macos` |
| `packages/computer-use/cua/src/config.ts` | +`approvalTimeoutMs`（union，默认 30000）、`offerSkill` **`default(false)` → `default(true)`** |
| `packages/computer-use/app-cast/src/index.ts` | +183/−13：导出 `AppCastTarget` / `AppCastOverlaySource` / `AppCastOverlays`，`ctx.appCastOverlays` 服务 +`sources` Map（每 key 单 owner，按注册序订阅） |
| 插件详情页 DOM 锚 `data-plugin-config` | **行号未漂**（仍 `711 / 761 / 897 / 903`）；`PluginManagerPage.module.css` **零 diff**，`.detailSections` 仍 `display:flex; flex-direction:column`（`:1604`） |
| `packages/client/ui-primitives/src/client/index.ts` | **零 diff**（导出名集合不变） |
| `packages/llm/llm/src/error.ts` | **零 diff**（错误码集合不变——本车新增的 `APP_ACCESS_TIMED_OUT` / `SYSTEM_INPUT_APPROVAL_TIMED_OUT` / `ASK_TIMED_OUT` **不在** llm 错误码表里，按错误码分类的插件不要去找） |
| `packages/settings/settings/src/index.ts`、`packages/skill/skill/src/index.ts` | **均零 diff**（设置核心与技能缝两车未动） |
| `vendor/cordis/src/context.ts` | **零 diff**（`ctx.root` 形态不变）；`vendor/cordis/package.json` 版本仍 `4.2.0` |
| `docs/tool-catalog.md` | **零 diff** |
| `docs/persistence-catalog.md` | **零 diff**（event 名集合与 SHA 表全同——本车不加持久化事件，超时"不记录任何权限决定"） |

---

## 核心变更

### 1. 🔴 应用投屏叠加层：新缝 `ctx.appCastOverlays` + 新槽 `app-cast.overlay`

设计依据：`.agents/notes/implemented/architecture/2026-12-14-app-cast-post-effects.md`（"Render preview effects in their owning Client plugins"）。

- **为什么**：预览采集的是窗口像素，虚拟指针原来画在**另一个原生窗口**里；静止指针的光晕在动，也要为那个窗口额外采集一次。改成「采集插件出视频、各显示插件在自己的 Client 侧叠加层里画」后，动画不再进采集链路。
- **宿主侧**（`packages/computer-use/app-cast/src/index.ts`）：`ctx.appCastOverlays.register(source)`，`source = { key, watch(target, changed) }`；`target = { sessionId, windowId, documentId }`（**CUA 目标 ≠ 展示它的文档**，菜单/附着面板会不同）；每 key **单 owner**，注册序即订阅序；返回的 disposer 只撤自己。
- **Client 侧**（`packages/computer-use/app-cast/src/client/mount.ts`）：`shell.overlay`（AppCast 的 FloatLayer）**声明 children** `'app-cast.overlay': { kind:'keyed', scope:'root' }`；owner props = `{ data, width, height, frameRate }`（尺寸是**原生窗口单位**，不是 CSS px）。
- **首个占用者**：`cua-animations` 的 `Pointer`（key `cua-pointer`）：CSS 在浏览器刷新率上画指针、视频按采集帧率、Host 侧原生动画即时播放——**三套节奏彼此独立是有意设计，不要"对齐"它们**。
- 槽位属性：`replaceRisk: 'shadows-shipped-ui'`（注册已占 key 会**替换**占用者并盖掉官方指针）。

```ts
// Client 半：注册一个叠加层（key 必须与 Host source 的 key 一致）
return {
  inject: ['slots', 'appCastOverlays'],
  apply(ctx) {
    ctx.slots.inject('app-cast.overlay', () => ctx.slots.register(
      { name: 'app-cast.overlay', key: 'my-pointer' },
      () => React.createElement('div', null, 'overlay'),
    ))
  },
}
```

```ts
// Host 半：为该 key 供数据（几何变化也要发——仅位置变化同样算变更）
ctx.inject(['appCastOverlays'], (ctx) => {
  ctx.effect(() => ctx.appCastOverlays.register({
    key: 'my-pointer',
    watch: (target, changed) => {
      changed({ /* AppCastOverlayData['data'] */ })
      return () => { /* 停止订阅 */ }
    },
  }))
})
```

**即时含义**：想在预览里画东西的插件**不再需要**抢原生窗口/自己采集；但**必须 Host+Client 成对**——只注册槽不注册 source = 永久不渲染（无错误、无 schema 报错），只注册 source 不注册槽 = 数据无人消费。

### 2. 🔴 阻塞式提问与审批的宿主级超时（`ASK_TIMED_OUT` 的第三种语义）

设计依据：`.agents/notes/implemented/feature/2026-12-15-blocking-question-deadlines.md`。触发场景：**无人值守的 Computer Use 审批会把一个 Turn 无限期挂住**。

| 概念 | 旧（rc.2） | 新（rc.3） |
|---|---|---|
| 阻塞请求的期限 | 无（`wait` 缺省 = 无卡片键的阻塞请求，永久等） | `AskUserQuestionRequest.timeoutMs`（整数 1..2147483647），宿主发 `timeout.id: QuestionTimeoutId` |
| 观察期限 | 只能靠前端本地倒计时（`attachWait` 流） | `@Remote({mode:'stream'}) watchTimeout(agent, id, signal): AsyncIterable<{remainingMs}\|{held:true}>` |
| 取消期限 | — | `@Remote holdTimeout(agent, id): boolean`（**永久**关闭到期，问题仍可答；**只有 owner 能 hold**） |
| 到期行为 | — | 宿主取消请求，`ask()` 以 `ASK_TIMED_OUT` 拒绝，**Turn 保持活跃**（不写任何权限决定） |
| 请求类型 | `interface AskUserQuestionRequestEvent { questions; agent?; signal?; wait? }` | `type = { … } & ({ wait?; timeout?: never } \| { wait?: never; timeout: {id} })`——**两者互斥，构造两个都传 = 类型错** |

- **语义分界**：`wait` = 前台可认领的等待（Client 可 `attachWait` 拿剩余时长，断开会暂停）；`timeout` = **宿主强制**的阻塞期限（观察不暂停计时器，`hold` 才永久解除）。**把 `wait` 的超时规则套到 `timeout` 上必错**。
- **Client 面**：`QuestionCardSnapshot.autoReject = { remainingMs, hold }`（与可编辑的 `countdown` **分开显示**；`PendingQuestion.setAutoReject()` 驱动）；审批卡 `ApprovalCardInput.rejectCountdown = { remainingMs, onClear }`——**指针移入卡片 / 切到该会话 / 在卡片上用键盘**时 Host 确认后取消到期。
- **CUA 侧**：`cua` 的 `approvalTimeoutMs`（默认 **30000** ms，可设正整数或 `false` = 无限期）；**只有挂载了 `ui-cua` 的 profile**（Web / Desktop）才生效——`resolveApprovalTimeoutMs` 里 `ctx.get('cuaInputPreference') === undefined` 就直接不启用（"别处没有可见倒计时，审批会无声过期"）。首次使用提示（`FirstUseNotice`）用同一期限，倒计时在「知道了」上；手动关掉提示会让**同一次调用里随后的应用审批不再超时**。
- **错误码**：`APP_ACCESS_TIMED_OUT` / `SYSTEM_INPUT_APPROVAL_TIMED_OUT`（CUA 审批到期）/ `ASK_TIMED_OUT`（提问到期）——这三个都**不在** `packages/llm/llm/src/error.ts` 的错误码表里，别按 llm 错误面去找。

### 3. 🔴 两个默认值翻转（rc.2 立的默认，rc.3 全反）

| 字段 | rc.2 | rc.3 | 后果 |
|---|---|---|---|
| `ui-cua.enabled`（`packages/computer-use/cua/src/index.ts:637`） | `Schema.boolean().default(false).volatile()` | **`default(true)`** | macOS/Windows 上**默认就加载**原生 provider、窗口预览、`cua`/`cua_run_code` 工具；profile patch 里**不写** `ui-cua.enabled` 的，行为从"关"变"开" |
| `cua` provider `offerSkill`（`config.ts:50`） | `default(false)` | **`default(true)`** | 内置 `computer-use` 技能**默认注册**；在**同一 registry 层**里**优先于**同名用户/自定义技能（**project 技能仍优先于内置**） |

对应官方指南：`v0.3.0-rc.2/cua-default-enabled/`、`v0.3.0-rc.2/computer-use-skill/`（**目录挂 rc.2、落地 rc.3**）。

**升级处方（必须写进发布说明）**：
1. 想保持关闭 → 在 profile 的 `cordis.patch.yml` 写 `- id: ui-cua` + `config: { enabled: false }`（或在 **Plugins → Built-in plugin settings → Computer use** 关掉，落到同一字段）。
2. 想保持「不提供内置技能」→ 在**原生 provider 条目**上写 `offerSkill: false`（macOS 用 `cua-macos`、Windows 用 `cua-windows`）；**patch 会替换整条配置，其余字段要一并保留**。
3. rc.2 自动迁移逻辑（`migrate-cua.ts`）**只在"原本被选中"时**才写 `enabled: true`；**本车之后**默认已开，所以"只在 `dependencies` 里残留 `cua-bundle`"的 profile 仍是**只删依赖、不打开**——两条规则不冲突。

### 4. 🔴 内置 `chat` preset 收紧工具面 + 工作目录行变可选

官方指南：`v0.3.0-rc.2/chat-tools/`（**挂 rc.2、落地 rc.3**）。

- Web / Desktop / `sdk-preset` 的内置 `chat` preset 现在**只提供** `web_search` / `web_fetch`（有则提供）；启用 Computer use、Change requests & worktrees 等插件**不再**把它们的工具带进 Chat。调用被排除的名字返回 **`UNKNOWN_TOOL`**。
- 实现方式（`packages/bundle/{web-app,sdk-preset}/presets/chat.patch.yml` 各 +8 行）：
  ```yaml
  - id: optional-working-directory-context
    name: '@deepseek-ai/dsh-working-directory-context'
    config:
      required: false
  - id: tool-registry-native
    name: '@deepseek-ai/dsh-tool-registry-native'
    config:
      allow: [web_search, web_fetch]
  ```
- **Chat 不再发例行的 `Current working directory:` 行**（历史消息保留）；恢复的会话可能收到「早前的运行时上下文不再适用」的通知；目录变更与自动恢复仍各自发通知。
- 新配置面：`@deepseek-ai/dsh-tool-registry-native` 的 `Config.allow?: string[]`（缺省 = 全部可见工具，空数组 = 一个都不给）；`@deepseek-ai/dsh-working-directory-context` 的 `Config.required?: boolean`（默认 `true`；`false` 时在"可选运行时上下文被抑制"的场合省略该行，被抑制的是**显示**不是**校验**——`ensure` 仍由宿主做）。
- **替代行名注意**：指南里提到的 `optional-working-directory-context` 是**行 id（alias）**，底层仍是 `@deepseek-ai/dsh-working-directory-context`；profile patch 若自己覆盖 `preset-chat.config.plugins`，要保持内置行为就得把这两行搬进去（并替换掉已有的 root registry 行），persona 上保留 `includeRuntimeContext: false`。

### 5. 🟡 Computer Use 面其余实质改动（同车附带）

- **首次使用提示**（`cua/src/client/FirstUseNotice.tsx` +138 行、`first-use.ts` +41、client `locales.ts` +104）：对每个 profile 的第一次应用选择前显示一次；**超时即关闭且不保存**，下次选应用会再显示。10 语键随 `locales.ts` 一起进。
- **`cua-animations` 拆双编译工程**（`tsconfig.client.json` / `tsconfig.host.json` / `tsdown.config.ts`）：插件作者若照抄它的构建配置，注意 **host/client 两套 tsconfig** 已是该包的标准形态；新增 `Pointer.tsx`（叠加层首个占用者）、`src/css-modules.d.ts`。
- **原生面**（不在插件契约内，仅供定位）：macOS `PresentationWindow.swift` +127/−64（**本 tag 提交标题就是修它的父子关系**）、`Main.swift` +7；Windows `Input.cs` +64/−80、`HeldInputs.cs` +32/−15、`WindowFeedback.cs` +91/−9；`cua-windows` 的 `WindowCapture.cs` 改 1 行。**Windows 的指针/反馈逻辑大改，但都是原生实现，不产生 `ctx.*` 面。**
- `docs/subsystems/computer-use.md` +18：新增 `ctx.appCastOverlays` 的 cordis-catalog 段；正文首段改「available on macOS and Windows **and on by default**」。
- `docs/subsystems/working-directory.md` +3/−4：模型上下文段改写为「默认仍给模型看目录（即使可选上下文被抑制）；preset 可把它标成可选」。
- `packages/preset/persona/README.md`：`includeRuntimeContext: false` 的语义从「required 上下文仍保留」收紧为「**只保留在本 scope 内被标为 required 的上下文**，工作目录默认 required」。

---

## 行为对照（同一操作在 rc.2 / rc.3 的结果）

| 操作 | rc.2 | rc.3 |
|---|---|---|
| macOS/Windows 上装好 DSH、不动任何配置 | Computer use **关**（`ui-cua.enabled` 默认 false） | Computer use **开**（默认 true），模型能看到 `cua`/`cua_run_code` |
| 在 Chat 模式下让模型用 `cua` 或 worktree 工具 | 可能可用（视插件） | **`UNKNOWN_TOOL`**（只留 `web_search`/`web_fetch`） |
| 无人值守时弹出的应用审批没人点 | **永久挂住**该 Turn | 30s 后 `APP_ACCESS_TIMED_OUT`，Turn 继续 |
| 调用 `ask_user_question` 且传 `timeoutMs: 60000` | 字段不存在（被忽略/类型错） | 宿主 60s 后取消，`ask()` 抛 `ASK_TIMED_OUT` |
| 想让自己插件在窗口预览上画指针/高亮 | 抢原生窗口或自带采集 | `ctx.appCastOverlays.register` + `app-cast.overlay` 槽，成对注册 |
| 从包根 import `ui-primitives` 组件值 | 静默 undefined | 同（本车未动） |
| 读 `ctx.root` / 解析会话 JSONL / 按 llm 错误码分支 | — | 全部零 diff，**不用改** |

---

## 即时含义（对插件作者）

1. **本车是"加性为主"的一车**：新缝 `appCastOverlays`、新槽 `app-cast.overlay`、新 remote 2 个、新配置字段 4 个——**没有任何面被删或改名**。
2. **两处断裂来自默认值，不来自签名**：`ui-cua.enabled` 与 `offerSkill` 翻转。它们**编译期完全无感**，只在"用户升级后行为变了"这一刻暴露——所以必须写进发布说明与升级指引。
3. **`AskUserQuestionRequestEvent` 从 interface 变互斥联合**：如果你的代码**构造**这个对象（而不是只消费），传 `wait` 的同时传 `timeout`（或反之）会**类型报错**；只 `...spread` 转发一般不受影响。
4. **新槽是 `scope: 'root'` + keyed + `replaceRisk: shadows-shipped-ui`**：注册已占 key（`cua-pointer`）会**替换官方指针**，不是叠加。
5. **`.agents/notes` 之外的 `snapshots/` 目录 23 文件 +539/−430** 是本仓自己的快照产物，不是插件契约。
6. **Don't panic 清单**（本车零 diff，别再翻）：装载判据、`SESSION_FORMAT_VERSION`、`engines.node` 的值、工具目录、primitives 导出名、settings 核心、`ctx.root`、locale（`LOCALE_IDS` / 发 8 语）、持久化 event 集合、插件详情页行号（仍 711/761/897/903）。

---

## 未核实项（PENDING，不编数）

- **`ui-cua.enabled = true` 在"仅 Desktop 打包"与"源码检出 + `DSH_RUNTIME_MODE=node`"两种形态下的实际表现**：本车只读到 schema 默认值与 e2e 断言（`apps/web/tests/scaffold.ts` 现在**为普通场景显式 pin `enabled: false`**），**未在真机 macOS/Windows 上跑一遍"升级后自动开"**。
- **`APPCastOverlayData['data']` 的字段全集**：只读到类型名与 `{ data, width, height, frameRate }` 包装，未展开内部结构（`packages/computer-use/app-cast/src/types.ts` 可查）。
- **`chat` preset 在非 Web/Desktop 载体（CLI、自定义 bundle）是否同样收紧**：本车只读到两处 preset 文件（`web-app` / `sdk-preset`），CLI 侧未见对应 patch 改动。

---

## 复核命令（只留跑法模板，命令体不复制）

> 命令体的唯一真源是 `maintenance/skill-anchor-map.yaml` 的 `evidence`（rc.3 段 6 张卡、21 条 `MAIN:` 探针，每行尾注释就是期望输出）——跨仓直达 [skill-anchor-map.yaml](../../../dsh-docs-deliverables-skill/maintenance/skill-anchor-map.yaml)。本节只给跑法：**不复制任何带裸 tag 的命令体**；数值结论的主位 见 `plugin-framework/v0.3.0-migration.md` §二十 20.1。

```bash
cd <ws>/deepseek-harness
R=dsh-v0.3.0-rc.2      # 基线 tag
T=dsh-v0.3.0-rc.3      # 目标 tag（本页）
# 1) 定位：git tag --list 'dsh-v0.3*' --sort=-v:refname | head -1
# 2) 取任一探针：把 anchor-map evidence 行里的裸 tag 换成 "$R" / "$T"，例：
git rev-parse "$T:packages/boot/app-boot/src/plugin-compatibility.ts"
# 3) 照 evidence 行尾注释核对期望（# 2e4ca5736a77 / # 140 / # 152 …）
```

---

## 时间线

- `2026-12-16 14:24:43 +08` — `dsh-v0.3.0-rc.3` tag（`181d6850adc0aee018af2e4d66def7f42f23e3be`，PR #10635）
- `2026-12-16` — npm `latest` / `next` 实测均指向 `0.3.0-rc.3`（`alpha` 仍 `0.3.0-alpha.1`）
- `2026-12-16` — 本页登记（第十一轮同步；基线 `dsh-v0.3.0-rc.2`，缺口 1 个版本）
- 车次体量（commits / files / +− 行）不在此复述 → 见 `plugin-framework/v0.3.0-migration.md` §二十 20.1
