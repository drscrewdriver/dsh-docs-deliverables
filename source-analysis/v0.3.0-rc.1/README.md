# DSH 0.3.0-rc.1 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.3.0-rc.1`（`bb6cdc38265d7e445b9ae6e18ff025cc918a9b87`，2026-12-12 18:18:00 +08，PR #10360）
> **npm 状态**: **现 `next` 标所指**（0.3.0-rc.1）；`latest` 仍 `0.2.2-rc.5`、`alpha` 仍 `0.3.0-alpha.1`——**稳定通道没换线**
> **性质**: **线内收口车**——0.3.0 线第二个 tag，把 alpha.1 刚发的实验性 bundle 撤回（`client-ui-rewind` 全删）、把 Session 面板活动条目的操作位补到终态（槽 +1）、把 CUA 的偏好族按 preview 的样子补齐（animation）。**装载判据、会话格式、Node 地板、工具目录、primitives 导出面、持久化契约全部零 diff**——这是「零动作车」，代码面几乎不需要改。
> **统计**: 21 commits，`git diff --stat dsh-v0.3.0-alpha.1 dsh-v0.3.0-rc.1` = **693 files changed, +3342 / −3647**（排掉 693 个 package.json 的版本行后实质改动更少）

---

## 关键事实

| 面 | alpha.1 → 0.3.0-rc.1 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`，第 **13** 个连续同 blob tag） |
| `SESSION_FORMAT_VERSION` | **保持 4**；`SessionOrigin` 仍三变体 `'subagent' \| 'side' \| 'rewind'`（文件零 diff） |
| 根 `engines.node` | **保持 `^24.22.3 \|\| >=26.13.1`**（`package.json` 只改 `version` 行）；`packageManager` `pnpm@11.28.5` |
| `docs/capability-seams.md` | **缝名 −1**（139 → **138**）：删 `rewind`（**唯一真删的缝，不是改名**）；`docs/module-graph.md` 同步删 4 行 |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **key +1 / −0**（149 → **150**）：`conversation.session.panel.activity.item.actions`；另**清空两处 occupant**（`conversation.chat.user-actions` 的 `rewind-retract`、toast 席位的 `rewind.overlay`） |
| 包结构 `packages/**/package.json` | **包总数 445 → 444**（−1，无新增）：删 `packages/experimental/client-ui-rewind` |
| `docs/upgrade-guide/` 主题 | **277 → 278**（+1）：`v0.3.0-alpha.1/client-ui-rewind-removed/`（**目录名 = 被封装的 alpha.1，落地在本车**） |
| `docs/persistence-catalog.md` | **零 diff**（65 event、SHA 全同）——`origin:'rewind'` 数据面保留 |
| `docs/tool-catalog.md` | **零 diff** |
| `packages/client/ui-primitives/src/client/index.ts` | **零 diff**（导出名集合不变） |
| `packages/settings/settings/src/index.ts` | **零 diff**（blob 未变） |
| `packages/skill/skill/src/index.ts`（`ctx.skills` 注册面） | **零 diff** |
| `vendor/cordis/src/context.ts` | **零 diff**（`5cbb27d6c6ed`） |
| `vendor/**/package.json` | **18 个各改 1 行版本串**，**源码零 diff**：cordis `4.2.0-alpha.4` → `4.2.0`（转正） |
| 插件详情页 DOM 锚 `data-plugin-config` | 行号 **708 / 758 / 894 / 900**（与 alpha.1 相同，未漂） |
| `docs/config-catalog.md` | 两处源行号漂：cua `src/index.ts:591`→`:601`、cua-animations `src/index.ts:24`→`:25`；内容 +`blockAnimations` 两行、−`client-ui-rewind` 包行 |

---

## 核心变更

### 1. 🔴 `@deepseek-ai/dsh-client-ui-rewind` 全量撤场

官方指南 `v0.3.0-alpha.1/client-ui-rewind-removed/`。这个包**生命周期只有一车**——alpha.1 发布、rc.1 删除。被删的六样东西：

| 面 | 旧（0.3.0-alpha.1） | 新（0.3.0-rc.1） |
|---|---|---|
| 包 | `packages/experimental/client-ui-rewind`（10 文件：`.`、`/client`、`/remote`、`/typert`、`/types`、`*.yml`、`locale/*.json`） | **整个目录不存在**；包数 445→444 |
| 能力缝 | `ctx.rewind`（`packages/experimental/client-ui-rewind/src/index.ts:19`，`RewindController`） | **删**（缝表 139→138） |
| Remote | `rewind.rewind`（`RewindRequest` → `RewindResponse`） | **删**（`cordis-host-runner/src/api-catalog.ts` 的三块 `SERVICE_API.rewind` + `TYPE_API.{RewindRequest,RewindResponse}`） |
| 槽 occupant | `conversation.chat.user-actions` ← `client-ui-rewind RetractAction id 'rewind-retract'` | occupant **清空**（槽本身仍在） |
| 槽 occupant | toast 席位 ← `client-ui-rewind RewindOverlay id 'rewind.overlay'` | occupant **删**（槽仍在） |
| UI | 已发送消息下的「撤回并从此处重来」按钮 | **消失**（用户可见） |

**没有删的东西（关键）**：`SessionOrigin = 'subagent' \| 'side' \| 'rewind'` 不变、`docs/persistence-catalog.md` 零 diff、`origin:'rewind'` 的历史会话**仍按普通会话可读**（官方指南正文明确）。删功能 ≠ 删历史数据的解析分支。

**profile 残留 = 加载失败**（官方指南 Migration 四步）：
1. 停掉非 HMR 的 dsh 进程，`dsh plugin --profile <name> remove @deepseek-ai/dsh-client-ui-rewind`；由别的工具维护的 profile 要手删 `dsh.profile.bundles` 与 `dependencies`。
2. 从 `$DSH_HOME/profiles/<name>/cordis.patch.yml`、`$DSH_HOME/cordis.patch.yml`、`--patch` overlay 中删掉 `id: rewind` / `name: '@deepseek-ai/dsh-client-ui-rewind'` 行；从 `$DSH_HOME/profiles/<name>/compatibility.json` 删 `@deepseek-ai/dsh-client-ui-rewind@…` 键。
3. 外部插件代码删该包（及子路径）的 import 与 `ctx.rewind` / `rewind` Remote 调用。
4. `dsh --profile <name> --dump-config` 确认展开树里既无包也无行，插件管理页不再显示失败条目，`origin:'rewind'` 会话仍能从侧栏打开。

### 2. 🟡 槽 +1：`conversation.session.panel.activity.item.actions`

`packages/client/ui-session-panel/src/client/slots.ts:64`（owner props 接口 `:131`，`SessionPanelProps` inject 联合 `:355`）。**kind `keyed` / scope `session` / `inline: true`**。

语义（照抄源码 JSDoc）：**活动条目「行尾」的操作位**，按活动 `id` 派发 key，用于「行自身 `action` 之外」的操作（例如把条目在别处打开）。**占位后该活动每一行都在这一列渲染**，取代行尾的 `goto` 箭头（因为点行本身已导航）；其后仍保留 `expand` 折叠箭头。条目对某 item 渲染空 → 该行这一列为空。

owner props 三个字段：

```ts
export interface SessionPanelActivityItemActionsOwnerProps {
  readonly itemId: string                                              // 活动内条目 id
  readonly status: SessionPanelActivityItemStatus                      // 7 值生命周期状态
  readonly dismissOverlay: () => void                                  // 关掉浮层；docked 时无效果
}
```

已占 key：**`subagents`**（`client-ui-subagent` 新增的 `SubagentRowActions.tsx`，把 `openChildAside` 从 catalog 注入里抽出来做成行尾按钮，`ui-subagent/src/client/index.ts` 里 `ctx.slots.inject('conversation.session.panel.activity.item.actions', …)`）。

`docs/subsystems/slots.md` 的槽树同步更新：该槽挂在 `activity.item.content` 之后、标 `[keyed, inline]`。

### 3. 🟡 CUA 偏好族补齐：`blockAnimations` / `animationsAvailable()` / `ctx.cuaAnimationPreference`

`@deepseek-ai/dsh-cua` 把「preview 偏好」的形状复制了一份给 animation：

| 面 | 变化 |
|---|---|
| 配置 | `Config` +**`blockAnimations: Volatile<boolean>`（默认 `false`）**——「把其它插件显示的边框与指针动画切成静态 reduced motion」（`packages/experimental/cua/src/index.ts:607` 接口 / `:613` schema） |
| Remote | `ctx.computerUse` +**`@Remote animationsAvailable(): boolean`**（"Read whether a loaded plugin displays operation animations"） |
| 实验缝 | ui-cua 新 `ctx.cuaAnimationPreference`（`:586`）= `{ blocked, onChange(listener) → disposer, register() → disposer, available() }`，与 `cuaPreviewPreference` 同形；本车把两者抽成 `registerable(field, label)` 工厂（`:626`） |
| 消费方 | `cua-animations`（原生 feedback：`WindowFeedback.cs/.swift`、`FeedbackPointer.swift`、`Presence`/`Instruction` 指令下发）；`cua-windows` 的 `SharedJob`/`SharedRuntime` 分工 |

⚠ **提供方是 ui-cua（profile 行 `@deepseek-ai/dsh-client-ui-cua`），不是 `@deepseek-ai/dsh-cua`**——自建组合不挂 ui-cua 时 `ctx.inject(['cuaAnimationPreference'])` 永远等不到。

### 4. ⚪ vendor 全家版本抬升（源码零 diff）

18 个 `vendor/**/package.json` 各改 1 行：cordis `4.2.0-alpha.4`→**`4.2.0`**（转正）、cosmokit 1.10.0、element 0.3.1、fetch-file 1.0.4、group 1.2.0、hmr 1.2.0、http 1.6.1、im/adapter-{lark,qq,telegram} 4.0.1、im/core 5.0.1、im/element 4.0.1、im/markdown 4.0.1、include 1.2.0、loader 1.2.0、logger-console 1.2.0、schemastery **3.20.0**、timer 1.3.0。

`vendor/cordis/src/**` **零 diff** → `ctx.root` 符号键、`Service.config`、`resolveIntercept`/`mergeIntercept`、`symbols.decorator`、inject 优先级、isolate 回落这七项（0.2.3-alpha.1 的 VD-022-023-08 结论）**全部保持**。**「4.2.0 转正」不是框架换代。**

### 5. ⚪ 实验区内部改动（对外零动作）

| 包 | 改动 |
|---|---|
| `experimental/app-cast` | `Capture.visit` 从 `state` 提到对外形状（按 viewer 单调访问序做 LRU 淘汰）；新增**按 `(windowId, sessionId)` 记忆已 dismiss 的预览（直到插件重启）**——`dismissed: Map<SessionId, Set<string>>` + `isDismissed()`，在 `cua/operation-submit` 入口、admission、`begin` 三处闸；Retry RPC 精简（去掉 wire 上的 `visit` 字段） |
| `experimental/cua-animations` | 消费 `blockAnimations`；原生层（Windows `WindowFeedback.cs` `OverlayChecks`、macOS `WindowFeedback.swift`/`FeedbackPointer.swift`/`Animator.swift`）行为收敛；README/README.zh 重写 |
| `experimental/cua-windows` | 原生 `SharedJob.cs`/`SharedRuntime.cs` 分工（+188/−0 行 C#） |
| `client/ui-subagent` | 新增 `SubagentRowActions.tsx`（+83），用上新槽；`SubagentCatalogInjected` **形状未变**（仍 `openChild`/`openChildAside`/`refreshProjection`/`prepareCatalog`），`describeCatalogEntry` 改为导出 |
| `client/ui-session-panel` | `ActivitySection.tsx`/`.module.css`（+54 行 CSS）为行尾操作列让位；`activities.ts` 微调；`README` 双语 |
| `client/ui-primitives` | `HoverCard.tsx` 内部实现 + 新测试；**`src/client/index.ts` 导出面零 diff** |

---

## 对插件生态的影响（三档）

| 档 | 谁 | 动作 |
|---|---|---|
| 🔴 必改 | 源码里用过 `ctx.rewind` / `RewindRequest` / `RewindResponse` / `client-ui-rewind` 任一子路径的；profile 里有 `id: rewind` 行或 `dsh.profile.bundles` 里有该包的 | 按上文「1.」四步清干净。**别删 `origin:'rewind'` 的解析分支** |
| 🟡 可选 | 想在 Session 面板活动行尾加操作按钮的；想联动「减少动态效果」降级自绘动画的 | 用新槽（注意取代 `goto` 箭头）/ 读 `ctx.cuaAnimationPreference` |
| ⚪ 零动作 | 其余全部（含所有已按 `<0.4.0-0` 抬过上界的插件） | **代码零改动**；仅在枚举式 `engines.dsh` 清单里补 `0.3.0-rc.1` 一行（`next` 通道） |

---

## 未核实项

1. **本车未装机冒烟**：`activity.item.actions` 的实际渲染效果（占位后 `goto` 箭头确实被取代、`expand` 箭头仍在、空渲染时列留白）为源码 + 官方 `docs/subsystems/slots.md` + 官方自用（`subagents`）三方印证，**未在 Web 实机点过**。
2. **`ctx.cuaAnimationPreference` 的运行态**（`blockAnimations` 切换后原生动画是否即时降级、`register()` 的 disposer 在插件卸载时是否被调用）未在 Windows/macOS 实机复现。
3. **app-cast 的 dismiss 记忆**为源码级（`dismissed` Map 三处闸），未做端到端验证。
4. **14 键探针串**：沿续 α 车口径未校准，本车未复跑（记 PENDING）；装载判据以闸门 blob 直测为准。
5. **`SessionOrigin` 的 `rewind` 变体是否会在后续车删除**未知——本车明确保留，但这是「代码删了、数据面留了」的典型悬空，下一车需重查。

---

## 复核命令

```bash
# 车体与规模
git -C $repo rev-parse dsh-v0.3.0-rc.1                                            # bb6cdc38265d；2026-12-12 18:18:00 +0800
git -C $repo rev-list --count dsh-v0.3.0-alpha.1..dsh-v0.3.0-rc.1                 # 21
git -C $repo --no-pager diff --shortstat dsh-v0.3.0-alpha.1 dsh-v0.3.0-rc.1       # 693 / +3342 / -3647

# 零动作面（应全为空）
git -C $repo --no-pager diff --stat dsh-v0.3.0-alpha.1 dsh-v0.3.0-rc.1 -- \
  packages/boot/app-boot/src/plugin-compatibility.ts \
  docs/persistence-catalog.md docs/tool-catalog.md \
  packages/client/ui-primitives/src/client/index.ts \
  packages/settings/settings/src/index.ts \
  packages/skill/skill/src/index.ts \
  vendor/cordis/src/
git -C $repo rev-parse dsh-v0.3.0-alpha.1:packages/boot/app-boot/src/plugin-compatibility.ts \
                       dsh-v0.3.0-rc.1:packages/boot/app-boot/src/plugin-compatibility.ts   # 均 2e4ca5736a77
git -C $repo grep -h 'SESSION_FORMAT_VERSION =' dsh-v0.3.0-rc.1 -- packages/core/session/src/types.ts | head -2   # 4 / SQLITE = 4
git -C $repo show dsh-v0.3.0-rc.1:package.json | grep -A2 '"engines"'                # ^24.22.3 || >=26.13.1

# §1 rewind 撤场
git -C $repo ls-tree -d --name-only dsh-v0.3.0-rc.1 packages/experimental/ | grep -c rewind   # 0（alpha.1 为 1）
git -C $repo ls-tree -r --name-only dsh-v0.3.0-alpha.1 -- packages/experimental/client-ui-rewind | wc -l  # 10
git -C $repo grep -n 'ctx\.rewind' dsh-v0.3.0-rc.1 -- packages | head                # 空（仅 docs/upgrade-guide 正文提及）
git -C $repo --no-pager diff dsh-v0.3.0-alpha.1 dsh-v0.3.0-rc.1 -- docs/capability-seams.md | grep '^-|'  # 只删 ctx.rewind 一行
git -C $repo --no-pager diff dsh-v0.3.0-alpha.1 dsh-v0.3.0-rc.1 -- packages/extensions/cordis-host-runner/src/api-catalog.ts | grep -c '^-'   # rewind 三块
git -C $repo grep -n 'SessionOrigin =' dsh-v0.3.0-rc.1 -- packages/core/session/src/types.ts        # :154 仍三变体

# §2 槽 +1
diff <(git -C $repo show dsh-v0.3.0-alpha.1:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -oE "^    key: '[^']+'" | sort) \
     <(git -C $repo show dsh-v0.3.0-rc.1:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts   | grep -oE "^    key: '[^']+'" | sort)   # +1
git -C $repo show dsh-v0.3.0-rc.1:packages/client/ui-session-panel/src/client/slots.ts | grep -n 'activity.item.actions'   # :64 / :131 / :355
git -C $repo grep -n "conversation.session.panel.activity.item.actions" dsh-v0.3.0-rc.1 -- packages/client/ui-subagent/src/client/index.ts

# §3 CUA
git -C $repo grep -n 'blockAnimations\|cuaAnimationPreference' dsh-v0.3.0-rc.1 -- packages/experimental/cua/src/index.ts
git -C $repo --no-pager diff dsh-v0.3.0-alpha.1 dsh-v0.3.0-rc.1 -- docs/config-catalog.md docs/subsystems/computer-use.md | head -40

# §4 vendor
git -C $repo --no-pager diff --stat dsh-v0.3.0-alpha.1 dsh-v0.3.0-rc.1 -- vendor/          # 18 files / 18 / 18
git -C $repo show dsh-v0.3.0-rc.1:vendor/cordis/package.json | grep '"version"'            # 4.2.0
git -C $repo rev-parse dsh-v0.3.0-alpha.1:vendor/cordis/src/context.ts dsh-v0.3.0-rc.1:vendor/cordis/src/context.ts  # 同 5cbb27d6c6ed

# 包 / 指南 / 缝
git -C $repo ls-tree -r --name-only dsh-v0.3.0-rc.1 -- packages | grep -cE '^packages/[^/]+/[^/]+/package\.json$'   # 444（alpha.1 为 445）
git -C $repo ls-tree -r --name-only dsh-v0.3.0-rc.1 -- docs/upgrade-guide | grep -c '/guide\.md$'                  # 278（alpha.1 为 277）
git -C $repo ls-tree -r --name-only dsh-v0.3.0-rc.1 -- docs/upgrade-guide | grep rewind-removed                    # 挂 v0.3.0-alpha.1/ 目录
diff <(git -C $repo show dsh-v0.3.0-alpha.1:docs/capability-seams.md | grep -oE '`ctx\.[A-Za-z0-9_]+`' | tr -d '`' | sort -u) \
     <(git -C $repo show dsh-v0.3.0-rc.1:docs/capability-seams.md   | grep -oE '`ctx\.[A-Za-z0-9_]+`' | tr -d '`' | sort -u)   # −1 rewind

# npm 态
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json   # next=0.3.0-rc.1；latest=0.2.2-rc.5；alpha=0.3.0-alpha.1
```

---

## 时间线定位

- 0.2.3 线：[`alpha.1`](../v0.2.3-alpha.1/README.md)（跨线重组车，声明 Node 地板）→ [`alpha.2`](../v0.2.3-alpha.2/README.md)（运行时统一车，近空 bump）→ [`alpha.3`](../v0.2.3-alpha.3/README.md)（客户端运行时换代：React 19 + 包根→`/client`）→ [`alpha.4`](../v0.2.3-alpha.4/README.md)（Session 数据层拆包 + Cordis 派发语义）。
- 0.3.0 线：[`alpha.1`](../v0.3.0-alpha.1/README.md)（执行宿主改名 + Session 状态层上移，跨 minor 开线）→ **`rc.1`（本车：线内收口——实验区撤场 + 活动条目终席 + CUA 偏好补齐）**。
- **闸门连续性**：`2e4ca5736a77` 至此在 **13 个 tag 连续同一**（0.2.2 线七车 alpha.2/alpha.3/rc.1–rc.5 + 0.2.3 线四车 alpha.1–alpha.4 + 0.3.0 线 alpha.1/rc.1）——但 `engines.dsh` 是**枚举/范围字符串**，`>=0.1.0-rc.8 <0.3.0-0` 的上界仍**不覆盖** 0.3.0 线，须 `<0.4.0-0`。
- **断代节奏**：0.3.0 线两车是「alpha.1 换命名空间 → rc.1 收口撤场」。**rc.1 是本库记录里第一台「代码面零动作车」**——上一台最接近的是 0.2.3-alpha.2（packages 3 文件仅注释），而这台连注释都没动，改的全是包删除、席位与版本串。
- **下一车观察点**：`SessionOrigin` 的 `rewind` 变体会不会被清（本车明确保留）；`activity.item.actions` 的 owner dispatch 集合会不会从 `subagents` 扩开；`cuaAnimationPreference`/`cuaPreviewPreference` 会不会合流成统一的「效果偏好」；`0.3.0` 正式版对 `latest` 的切换时点（现仍 0.2.2-rc.5）。
