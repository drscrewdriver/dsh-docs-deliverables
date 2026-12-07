# DSH 0.2.3-alpha.4 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.3-alpha.4`（`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`，2026-12-05 20:54:56 +08）
> **npm 状态**: **现 `alpha` 标所指**（0.2.3-alpha.4）；`latest`/`next` 未动（仍 0.2.2-rc.5，稳定通道在 0.2.2 线尾）
> **性质**: **Session 数据层拆包车 + Cordis 派发语义车**——`@deepseek-ai/dsh-session` 不再是插件（服务提供者拆成 `dsh-session-store`），Session 构造统一改走新缝 `ctx.sessionData`；同时 Cordis 事件派发改「跑完全部监听器 + 聚合成 `AggregateError`」、监听器当轮移除即不再执行。**闸门 blob 与 `SESSION_FORMAT_VERSION` 仍零换挡**，断裂全在「服务归属与调用形态」。
> **统计**: 737 commits，`git diff --stat dsh-v0.2.3-alpha.3 dsh-v0.2.3-alpha.4` = **4005 files changed, +141102 / −30538**

---

## 关键事实

| 面 | alpha.3 → alpha.4 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`） |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts`，blob `f6c42f6de232` → `07afd79c6f1b`） |
| 根 `engines.node` | **保持 `^24.22.3 \|\| >=26.13.1`**（`package.json`） |
| `docs/capability-seams.md` | **缝名 +10 / −1**（文件 `git diff --numstat` = 62 插 / 10 删；新增见核心变更 §1/§7，移除 `ctx.sessionFileReferences`） |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **key +2 / −1**（新增 `conversation.chat.user-actions`、`conversation.session.panel.activity.icon`；删 `conversation.session.panel.indicator`） |
| 包结构 `packages/**/package.json` | **包总数 428 → 444**（+16 / −0；diff 记 419 改 + 16 增），见核心变更 §1/§7/§9 |
| `docs/upgrade-guide/` 主题 | **231 → 255**（+24，全挂 `docs/upgrade-guide/v0.2.3-alpha.3/` 目录，见核心变更 §9） |
| `docs/persistence-catalog.md` | blob `65207abc0312` → `5e8fff0d65ed`（event 名集合未变，见「锚点刷新」） |
| `packages/skill/skill/src/index.ts`（`ctx.skills` 注册面） | blob `974b35ce0f02` → `25218a8484df`（事实未变，见「锚点刷新」） |
| `packages/client/ui-primitives/src/index.ts` | **仍不存在**（alpha.3 起值导出在 `src/client/index.ts`；本车新增 `packages/client/ui-react`） |
| 插件详情页 DOM 锚 `data-plugin-config` | 行号 **708 / 758 / 894 / 900**（旧 696 / 745 / 863 / 869） |

---

## 核心变更

### 1. 🔴 Session 层拆包：`dsh-session` 不再是插件，服务提供者拆成 `dsh-session-store`

`@deepseek-ai/dsh-session` 从「带 `apply()` 的插件」退化为**纯类型/工具包**（无 `apply`、无默认导出）；新插件 **`@deepseek-ai/dsh-session-store`**（`packages/core/session-store/`，描述即 "the plugin that provides ctx.sessions"）提供 `ctx.sessions` 服务。

| 面 | 旧（alpha.3） | 新（alpha.4） | 作者动作 |
|---|---|---|---|
| 组合行 | 写 `@deepseek-ai/dsh-session` 即当插件装载 | 同一行会抛 **`invalid plugin, expect function or object with an "apply" method`** | 组合清单里把 `dsh-session` 换成 `@deepseek-ai/dsh-session-store` |
| 类/工具函数 | `Session`/`SessionStore`/`SessionPreparation`/`appendPluginRecord`/`pluginRecordOf`/`foldSurface`/`canonicalHeader`/`headerEquals`/`validateSessionLog` 在 `-session` | 可执行实现迁到 `-store`（`packages/core/session-store/src/index.ts` 导出 `SessionPreparation`、`foldSurface`、`canonicalHeader`、`headerEquals`、`validateSessionLog`、`appendPluginRecord`（`:153`）、`pluginRecordOf`（`:169`），并实现服务）；**`foldRequestHeader` 不是迁址而是删除**（alpha.4 全树零命中） | import 由 `@deepseek-ai/dsh-session` 改 `@deepseek-ai/dsh-session-store`；用 `foldRequestHeader` 的按 §2 换写法 |
| 子路径 | `/surface`、`/fork`、`/locale/*.json` | **删除** → `ERR_PACKAGE_PATH_NOT_EXPORTED` | 不再 deep-import 子路径；`locale/*.json` 走 `-store` 的 `exports` |

`packages/core/session-store/package.json` 的 `exports` 只剩 `.` / `./src/*` / `./package.json` / `./locale/*.json`——这是 `/surface`、`/fork` 删除后报错的直接来源。

### 2. 🔴 Session 构造改走 `ctx.sessionData`（新增抽象服务 + 持久化提供者两包）

新增两包：**`@deepseek-ai/dsh-session-data`**（抽象服务，非插件；`packages/core/session-data/`）+ **`@deepseek-ai/dsh-session-data-persisted`**（提供者；`packages/session/session-data-persisted/`）。

**删除的构造入口**：`Session.create` / `Session.fromRestore`、`SessionStore.create/prepare/fork`，以及 `CreateSessionOptions` / `PrepareSessionOptions` / `RestoredSessionOptions` / `SessionForkSource` 四个选项类型。

| 旧（alpha.3） | 新（alpha.4） | 源码锚 |
|---|---|---|
| `Session.create(header, …)` | `ctx.sessionData.create(header, options?)` | `packages/core/session-data/src/data.ts:260` |
| `Session.create(id, meta, …)` | `ctx.sessionData.create(id, meta, options?)` | `packages/core/session-data/src/data.ts:270` |
| `Session.fromRestore(log, …)` | `ctx.sessionData.open(id, { mode: 'read' })` 得 `ReadonlySessionData` → `Session.fromData(data, { mode: 'restore' })` | `packages/core/session-data/src/data.ts:240`（`SessionDataReadOptions.mode:'read'`）|
| `SessionStore.create/prepare(...)` | `ctx.sessions.prepare(data, options)` | `packages/core/session-store/src/index.ts:634` |
| `SessionStore.fork(parent, childId, …)` | `parent.readonlyView().fork(childId, { at })` | `packages/core/session-data/src/data.ts:119` |
| （写方式恢复） | `ctx.sessionData.open(id, { mode: 'write' })` | `packages/core/session-data/src/data.ts:301`（可写重载）/ `:311`（只读重载） |

- **`open` 的两种 mode 分读写，`create`/`restore` 在构造选项上**：`open(id, { mode: 'write' })` 取可写数据（恢复写会话，`packages/core/agent-loop/src/index.ts:826` 即此调用）；`open(id, { mode: 'read' })` 取**只读快照** `ReadonlySessionData`（其 `persistedEventCount` 只数已存事件）。而 `SessionStore.prepare(data, options)` / `Session.fromData(data, options)` 的 `SessionConstructionOptions` 才是 **`{ mode: 'create' | 'restore' }`**（`packages/core/session-data/README.md` §"Augmented definitions"）。
- **`session/end-seed` 的补写判据**同样跟着数据来源走：`session-store` 内部按 `mode === 'restore'` 与 seed/继承 cut 决定是否补 `session/end-seed`（`packages/core/session-store/src/index.ts:274-276`）。
- **`foldRequestHeader` 无替代**：离屏读自行取日志**最后一条 `request/header`** 再用 `canonicalHeader` 折叠；在线读用 `session.requestHeader()`。
- **未挂提供者 = 创建失败**：`ctx.sessionData` 是抽象服务，未挂 `session-data-persisted` 时 AgentLoop 不加载、会话创建失败（`SESSION_DATA_SERVICE_UNAVAILABLE` 常量在 `packages/core/session-data/src/data.ts` 导出）。
- **能力缝**：`ctx.sessionData` 为本车新增 10 缝之一（见「关键事实」）。

### 3. 🟡 空 seed 语义：`seed: []` 不再在 seq 0 落 `session/end-seed`

显式传 `seed: []` 且**无 fork 血缘**时，alpha.3 会在 seq 0 追加一条 `session/end-seed`；alpha.4 不再追加，**后续所有事件的 seq 全体 −1**（日志更短、坐标平移）。

- 判据在 `packages/core/session-store/src/index.ts:274-276`：只有 `mode === 'restore'`、或非空 seed、或存在继承 cut（`needsInheritedSeedMarker`）时才考虑 `session/end-seed`。
- `@deepseek-ai/dsh-permission-presets`（`packages/interaction/permission-presets/`）按**新会话记录** `defaultPreset`；设置行 `packages/client/ui-permission-presets/src/client/settings-store.ts:124` 只写一条 `{ op:'set', path:['defaultPreset'] }`，且**只对之后创建的会话生效**（不切换、不改写当前会话）。
- 作者动作：任何**按固定 seq 索引事件**的代码（自定义日志解析、离线回放、快照对齐）需改按 `type`/相对于 `session/end-seed` 的偏移定位，不要假设「第一条是 end-seed」。

### 4. 🟡 Cordis 派发语义：异常聚合 + 当轮移除即不再执行

`vendor/` 下的 Cordis 派发实现（`emit/parallel/serial/bail/waterfall/events.dispatch` 六条路径统一）本车改了两件事：

| 行为 | 旧（alpha.3） | 新（alpha.4） |
|---|---|---|
| `ctx.emit()` 遇到监听器同步抛错 | 首个异常即中断派发 | **跑完所有监听器**，把同步异常聚合成 **`AggregateError`** 抛出，`errors` 数组**按监听器注册顺序**排列 |
| 监听器返回 promise 且 rejection | 影响派发 | **只记日志**，不影响其他监听器与调用方 |
| 派发中监听器被移除 | 本轮仍可能执行（快照时机不定） | **当轮不再执行**；`waterfall` 遇移除则顺延 `next` |

作者动作：①`try { ctx.emit(...) } catch` 的代码要按 `AggregateError` 处理（`err.errors` 逐条，而非单错）；②曾依赖「首个异常中断 → 后续监听器不跑」的顺序副作用要重审（现在**后续监听器一定会跑**）；③勾子/waterfall 里移除监听器现在是确定性行为，别再靠它做「本轮跳过」。对应指南 `v0.2.3-alpha.3/cordis-emit-error-isolation`、`cordis-listener-removal-snapshot`。

### 5. 🟡 槽目录与 chat 渲染器

`packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` 本车 **+2 / −1**：

| 槽 | 变动 | 替代 |
|---|---|---|
| `conversation.session.panel.indicator` | **删除** | 改用 `ctx.sessionActivities.registerSource(source)` 报「进行中的工作」，装饰图标注册到 **keyed 槽 `conversation.session.panel.activity.icon`**（`key: <source id>`，16px） |
| `conversation.chat.user-actions` | **新增** | 用户在 chat 节点上的动作席位（原无对应槽） |
| `conversation.session.panel.activity.icon` | **新增**（keyed） | 承接上一条的图标 |

`ctx.sessionActivities` 由 `packages/client/ui-session-panel/` 提供，见其 README §"Contribute a section" / §"Session island"：`registerSource` 返回 disposer（要挂 `ctx.effect`），重复 `id` 抛错；`observe(sessionId)` 返回 `ObservableSnapshot<readonly SessionActivity[]>`，面板开关挂载期间才订阅。

**chat 节点渲染器**：`conversation.chat.node` 的渲染器改由**槽 props** 拿 `usePresentation`（`packages/client/ui-chat/src/client/apply.ts:77`），`PresentationInjected` 类型**删除**；`ChatNodeHookContext.usePresentation` 与 `ChatPresentationPolicy.programCallsOpen` 变**必填**（后者见 `packages/client/ui-chat/src/client/presentation-policy.ts:24`，默认策略里按场景取 `false`/`true`）。判据：alpha.3 里还能 `import type { PresentationInjected }` 或省略这两个字段的写法，alpha.4 直接 tsc 断。指南 `v0.2.3-alpha.3/chat-node-presentation-hook`、`session-panel-indicator-removed`。

### 6. 🟡 工具执行：父级令牌变 `{ token, environment }`

`ToolExecutionInput.parent` / `ToolExecution.parent` 的类型由裸 token 改为 **`ToolCallParent = { token, environment }`**（`packages/core/tools/src/contracts.ts:277`、`:289`）。

作者动作：①构造/透传 `parent` 的地方补 `environment`（工具在哪个执行环境里跑就填哪个，缺了会让父级身份不完整）；②按 `parent.token` 取值的地方不用改（字段与类型都没变），但**把 parent 当整体做结构相等/序列化比较**的代码要改（多了 `environment`）；③指南 `v0.2.3-alpha.3/tool-call-parent`。

### 7. 🟡 Remote 命名空间重组 + desktopFiles 缝

`packages/api/settings-controller/`、`packages/api/workspace-files/`、`packages/api/session-controller/` 三处的 RPC/缝名本车重排：

| 旧（alpha.3） | 新（alpha.4） | 备注 |
|---|---|---|
| `session.modelCatalog` | **`models.catalog`** | 类型改从 `@deepseek-ai/dsh-api-settings-controller/types` 取 |
| `session.initializeDefaultModel` | **`models.initializeDefaultModel`** | 实现见 `packages/api/settings-controller/src/models.ts:122` |
| `session/canOpenWorkspacePath`、`session/openWorkspacePath`、`session/workspacePathApplications` | **`desktopFiles/canOpen`、`desktopFiles/open`、`desktopFiles/applications`** | 服务 `ctx.desktopFiles`（`packages/api/workspace-files/src/desktop-files.ts:48`） |
| `ctx.sessionController.workspaceDesktop()` | **`ctx.desktopFiles.hostDesktop()`** | 同上 |
| `nativeOpen` 配置在 `session-controller` 行 | **迁到 `workspace-files` 行** | **留在旧行会配置加载失败** |
| messageFeedback 三个操作（提交/查询/删除） | **先解析活会话**再操作 | `feedback/committed` 事件与冷写/冷读路径**删除**（本车全树已无该事件名） |

本车新增 10 缝中与本节相关：`ctx.remoteConfig`（`packages/boot/remote-config`）、`ctx.desktopFiles`、`ctx.modelController`、`ctx.imConnector`、`ctx.imConnectorController`、`ctx.sidechat`、`ctx.sessionAutoResume`、`ctx.toolEnvironments`、`ctx.environmentOption`、`ctx.sessionData`；移除 `ctx.sessionFileReferences`。

### 8. 🟡 外部依赖与协议换代：pi-ai 1.8.0 / 执行环境协议 1.0 / PTC 状态丢失

**pi-ai `1.3.0` → `1.8.0`**（`pnpm-workspace.yaml:83`，patch 文件名随之 `@earendil-works__pi-ai@1.8.0.patch`）：

- 内置模型目录：**删 310 个 model id / 增 362 个**（对 1.3.0 vs 1.8.0 的内置目录比对；本库未在本地重跑，见「未核实项」）。依赖具体模型 id 的清单要重核。
- **请求默认值 7 条**：①非 `api.openai.com` 的 `openai-completions` 推理模型，系统提示改用 `system` 角色；②工具全删时不再发 `"tools": []`；③`api.anthropic.com` 走 `message-threads-2026-08-12` beta，只发新增消息；④Anthropic 非严格 schema 保留根 `additionalProperties`/`$schema`/`$defs`/`definitions`；⑤`deepseek-flash` 支持 in-place 系统提示更新，而 `deepseek-v4-pro` 把后续系统消息**重放成 user 角色 system reminder**；⑥Groq 内置模型默认关严格工具 schema；⑦HTTP 413 的错误码从 `INVALID_REQUEST` 改 **`CONTEXT_WINDOW_EXCEEDED`**。
- 作者动作：按错误码分类的插件补 `CONTEXT_WINDOW_EXCEEDED`；自己拼 provider 请求体的代码核对①②③；指南 `v0.2.3-alpha.3/pi-ai-model-catalog`、`pi-ai-request-defaults`、`models-remote`。

**执行环境协议**：整数 `3` → **`{ major: 1, minor: 0 }`**；SSH daemon 路径改为 `~/.cache/dsh/environment/daemon-<protocol major>.js`，本版即 **`daemon-1.js`**（`packages/experimental/environment-ssh/src/bootstrap.ts`、`tests/bootstrap.spec.ts:122`）。旧协议 3 daemon（alpha.3 装在 `~/.cache/dsh/environment/daemon.js`）会被拒并报 **`ENVIRONMENT_DAEMON_UPGRADE_REQUIRED`**，报错带双方版本/协议、缺失能力、绝对路径与应升级哪一侧，且**不降级文件、不混协议**。作者动作：自定义 `daemonPath` 与 alpha.3 共用的目标机要重装 daemon（默认路径不指向旧文件，只有共用显式路径才会撞）。指南 `v0.2.3-alpha.3/environment-protocol-1`。

**持久 PTC provider 的状态丢失**：原「状态丢失提醒」改为由 **`ptc-runtime/state-lost`** 事件投递（`packages/core/tool-registry-ptc/src/ptc.ts:225`，payload `{ runtime, owner }`）。自定义 provider 在某 owner 的环境**永久不可用**时必须调一次 `this.reportStateLoss(owner)`（`packages/ptc-runtime/ptc-runtime/README.md` 明确「once per owner」，模式/工作区根变化同样触发退役）。指南 `v0.2.3-alpha.3/ptc-state-loss`。

### 9. ⚪ 其余变更

- **directory-picker 两个浏览器面**改成**常驻 Component Factory**（不再占槽）：`packages/client/ui-directory-picker-browse/` 等 README 记「两个浏览器面用 Component Factory 组合」；指南 `directory-picker-composition`。曾向旧槽注册的插件会**静默无渲染**。
- **desktop 新增公开 Development 通道**：指南 `desktop-three-channels`（三通道：普通 / 远程 / Development），desktop-files 远程面见 `desktop-files-remote`。
- **LiveShare**：插件 offer 改为**等 bundle 就绪再发**（指南 `liveshare-plugin-offer-waits-for-bundles`）。
- **CUA 相关 5 篇**：`cua-application-authorization`、`cua-macos-other-spaces`、`cua-macos-window-obscured`、`cua-system-input-default`、`macos-cua-foreground-input`（`desktop-three-channels`/`desktop-files-remote` 同族），面向官方 Computer Use 子系统，非插件契约面。
- **新增 16 包**（包总数 `428 → 444`，+16/−0，全加性；`git diff --name-status` 记 419 改 + 16 增）：
  `packages/boot/remote-config`、`packages/client/ui-react`、`packages/core/session-data`、`packages/core/session-store`、`packages/experimental/client-ui-environment`、`packages/experimental/client-ui-im-connector`、`packages/experimental/im-connector`、`packages/experimental/im-connector-lark`、`packages/experimental/im-connector-qq`、`packages/experimental/im-telegram-store`、`packages/experimental/session-auto-resume`、`packages/experimental/tool-environment`、`packages/fs/fs-env`、`packages/session/session-data-persisted`、`packages/util/bwrap`、`packages/util/file-operations`。
- **`packages/client/ui-react`**（`@deepseek-ai/dsh-client-ui-react`，`0.2.3-alpha.4`）：描述即「React, React DOM, and TanStack Virtual, provided to the browser module table by one replaceable row」——`dsh.client{platform:"web", immediately:true}`，`exports` 含 `.` 与 `./client`。**它是往浏览器模块表提供 react/react-dom/TanStack Virtual 的可替换行**，不是新的 UI 库；`ui-primitives` 的 devDeps react/react-dom 仍 `^19.3.1`（随 alpha.3 的 React 19 换代，本车未再动）。注意 `packages/client/ui-primitives/src/index.ts` **仍不存在**（只有 `src/client/` 与 stub `src/index.js`），alpha.3 的「包根 → `/client`」纪律继续有效。

### 9.1 本车 24 篇指南（全挂 `docs/upgrade-guide/v0.2.3-alpha.3/` 目录）

`git ls-tree -d --name-only <tag> docs/upgrade-guide/v0.2.3-alpha.3/` = **24** 个主题，`guide.md` 计 **24** 篇（guide.md 总数 231 → 255）。**目录名是 alpha.3，落地在 alpha.4**——照目录名写 peer 上界会误挡 alpha.3（同 alpha.1/alpha.2 的「目录名 = 变更所属版本，≠ 落地版本」纪律）。

| 族 | 主题 |
|---|---|
| Session 数据层（本车断裂核心） | `session-data-package`、`session-store-package`、`session-construction-data`、`session-empty-seed`、`session-panel-indicator-removed` |
| Cordis 派发 | `cordis-emit-error-isolation`、`cordis-listener-removal-snapshot` |
| 客户端渲染/槽 | `chat-node-presentation-hook`、`directory-picker-composition`、`desktop-files-remote`、`desktop-three-channels`、`message-feedback-live-sessions` |
| 模型/请求 | `pi-ai-model-catalog`、`pi-ai-request-defaults`、`models-remote` |
| 执行/工具 | `tool-call-parent`、`ptc-state-loss`、`environment-protocol-1` |
| CUA / 桌面 | `cua-application-authorization`、`cua-macos-other-spaces`、`cua-macos-window-obscured`、`cua-system-input-default`、`macos-cua-foreground-input` |
| 其它 | `liveshare-plugin-offer-waits-for-bundles` |

---

## 对插件作者的即时含义

1. **必做（组合清单里有 `@deepseek-ai/dsh-session` 的）**：换成 `@deepseek-ai/dsh-session-store`，否则报 `invalid plugin, expect function or object with an "apply" method`（§1）。
2. **必做（自己建/恢复/分叉会话的）**：`Session.create`/`fromRestore`/`SessionStore.create|prepare|fork` 全删，改 `ctx.sessionData.create/open` + `ctx.sessions.prepare` + `readonlyView().fork` + `Session.fromData`；组合需挂 `session-data-persisted`，否则创建失败（§2）。
3. **必做（按 seq 定位事件的工具）**：`seed: []` + 无血缘时不再有 seq 0 的 `session/end-seed`，后续事件 seq 全体 −1（§3）。
4. **必做（`try/catch ctx.emit` 或依赖派发顺序的）**：改按 `AggregateError.errors` 处理；后续监听器现在一定跑；当轮移除的监听器不再执行（§4）。
5. **应做（会话面板指示器）**：`conversation.session.panel.indicator` 删，改 `ctx.sessionActivities.registerSource` + keyed `conversation.session.panel.activity.icon`（§5）。
6. **应做（chat 节点渲染器）**：`usePresentation` 从槽 props 取，`PresentationInjected` 删，`ChatNodeHookContext.usePresentation`/`ChatPresentationPolicy.programCallsOpen` 必填（§5）。
7. **应做（Remote/桌面文件能力）**：`session.modelCatalog`→`models.catalog`、`session.initializeDefaultModel`→`models.initializeDefaultModel`、`session/*WorkspacePath*`→`desktopFiles/*`、`workspaceDesktop()`→`hostDesktop()`；`nativeOpen` 配置从 `session-controller` 行搬到 `workspace-files` 行（§7）。
8. **应做（按 LLM 错误码分支）**：补 `CONTEXT_WINDOW_EXCEEDED`（413）；自定义 PTC provider 调 `reportStateLoss(owner)`（§8）。
9. **装载判据**：枚举式 `engines.dsh` 清单需追加 `0.2.3-alpha.3`、`0.2.3-alpha.4` 两行（本车换 runtime 字符串；闸门 blob 未换挡，caret 主张仍不成立）。
10. **零动作者**：只用 `ctx.sessions` 读写会话、无自定义会话构造、不注入被删槽、不做 offset 级日志解析、不按错误码分支的插件。

---

## 锚点刷新

| 面 | alpha.3 | alpha.4 | 判据 |
|---|---|---|---|
| `data-plugin-config` 行号（`packages/client/ui-plugin-manager/src/client/PluginManagerPage.tsx`） | 696 / 745 / 863 / 869 | **708 / 758 / 894 / 900** | `git grep -n 'data-plugin-config' <tag> -- packages` |
| `session-format`（`packages/core/session/src/types.ts`） | `f6c42f6de232` | `07afd79c6f1b` | **值仍 4**（`SESSION_FORMAT_VERSION = 4`），blob 变但事实未变 |
| `persistence-catalog`（`docs/persistence-catalog.md`） | `65207abc0312` | `5e8fff0d65ed` | **event 名集合未变**（本车无新增/删除 event 名），纯 blob 漂移 |
| `skill seam`（`packages/skill/skill/src/index.ts`） | `974b35ce0f02` | `25218a8484df` | `ctx.skills` 注册面事实未变，blob 漂移 |
| `slot-catalog.ts` | — | — | **+2 / −1**（见 §5），key 集合变化需重算锚 |
| 包清单 `packages/**/package.json` | 428 | 444 | +16/−0（419 个改动 + 16 个新增），新增名单见 §9 |

---

## 未核实项

1. **本车未装机冒烟**：`ctx.sessionData` 拆包的**运行态**（尤其未挂 `session-data-persisted` 时 AgentLoop 的失败形态、`Session.fromData` 与持久化层的实际契合）仅源码+指南级 VERIFIED。
2. **pi-ai 目录数字（310 删 / 362 增）为目录级比对口径**，本库未在本地装 1.3.0/1.8.0 两版重跑（模型 id 集来自 installed pi-ai 包，不在 git 树内）。
3. **14 键探针串**：沿续 alpha.1/2/3 口径未校准，本车未复跑（记 PENDING）；装载判据以闸门 blob 直测为准。
4. `docs/capability-seams.md` 的 **+10/−1** 为缝名集合口径（文件层面 62 插 / 10 删，含说明文字）；新增 `experimental/*`（im/environment/session-auto-resume）是否暴露稳定插件契约缝，本轮只登记名单，未逐缝读实现。

---

## 复核命令

```bash
# 车体与规模
git -C $repo rev-parse dsh-v0.2.3-alpha.4                                        # da0d9842537f…；2026-12-05 20:54:56 +0800
git -C $repo rev-list --count dsh-v0.2.3-alpha.3..dsh-v0.2.3-alpha.4             # 737
git -C $repo --no-pager diff --shortstat dsh-v0.2.3-alpha.3 dsh-v0.2.3-alpha.4   # 4005 / +141102 / -30538

# 闸门零换挡
git -C $repo rev-parse dsh-v0.2.3-alpha.3:packages/boot/app-boot/src/plugin-compatibility.ts \
                       dsh-v0.2.3-alpha.4:packages/boot/app-boot/src/plugin-compatibility.ts  # 均 2e4ca5736a77

# 格式与 Node 地板
git -C $repo grep -h 'SESSION_FORMAT_VERSION =' dsh-v0.2.3-alpha.4 -- packages | head -2         # 4
git -C $repo show dsh-v0.2.3-alpha.4:package.json | grep -A2 '"engines"'                        # ^24.22.3 || >=26.13.1

# 缝 / 槽 / 包 / 指南
git -C $repo --no-pager diff --numstat dsh-v0.2.3-alpha.3 dsh-v0.2.3-alpha.4 -- docs/capability-seams.md   # 62 10
diff <(git -C $repo show dsh-v0.2.3-alpha.3:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -oE "key: '[^']+'" | sort) \
     <(git -C $repo show dsh-v0.2.3-alpha.4:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -oE "key: '[^']+'" | sort)   # +user-actions, +activity.icon, -indicator
diff <(git -C $repo ls-tree -r --name-only dsh-v0.2.3-alpha.3 -- packages | grep -E '^packages/[^/]+/[^/]+/package\.json$' | sort) \
     <(git -C $repo ls-tree -r --name-only dsh-v0.2.3-alpha.4 -- packages | grep -E '^packages/[^/]+/[^/]+/package\.json$' | sort) | grep -c '^>'   # 16
git -C $repo ls-tree -r --name-only dsh-v0.2.3-alpha.4 -- docs/upgrade-guide | grep -c '/guide\.md$'   # 255（a.3 为 231）
git -C $repo ls-tree -d --name-only dsh-v0.2.3-alpha.4 docs/upgrade-guide/v0.2.3-alpha.3/ | wc -l       # 24

# §1/§2 Session 拆包
git -C $repo show dsh-v0.2.3-alpha.4:packages/core/session-store/package.json | grep -E '"name"|exports' -A6
git -C $repo grep -n 'export {' dsh-v0.2.3-alpha.4 -- packages/core/session-store/src/index.ts | head
git -C $repo show dsh-v0.2.3-alpha.4:packages/core/session-data/src/index.ts | head -20
git -C $repo grep -n 'create(\|fork(\|prepare(' dsh-v0.2.3-alpha.4 -- packages/core/session-data/src/data.ts packages/core/session-store/src/index.ts | head

# §4/§5/§6
git -C $repo grep -n 'programCallsOpen' dsh-v0.2.3-alpha.4 -- packages/client/ui-chat/src/client/presentation-policy.ts
git -C $repo grep -rn 'PresentationInjected' dsh-v0.2.3-alpha.4 -- packages | head        # 空
git -C $repo grep -n 'ToolCallParent' dsh-v0.2.3-alpha.4 -- packages/core/tools/src/contracts.ts

# §7 Remote 重排
git -C $repo grep -n 'initializeDefaultModel' dsh-v0.2.3-alpha.4 -- packages/api/settings-controller/src/models.ts
git -C $repo grep -n 'desktopFiles' dsh-v0.2.3-alpha.4 -- packages/api/workspace-files/src/desktop-files.ts
git -C $repo grep -rn 'feedback/committed' dsh-v0.2.3-alpha.4 -- packages              # 空（事件已删）

# §8 依赖与协议
git -C $repo grep -n 'pi-ai@' dsh-v0.2.3-alpha.4 -- pnpm-workspace.yaml                # 1.8.0（a.3 为 1.3.0）
git -C $repo grep -rn 'ENVIRONMENT_DAEMON_UPGRADE_REQUIRED' dsh-v0.2.3-alpha.4 -- packages/experimental/environment-ssh/src
git -C $repo grep -rn 'daemon-1\.js' dsh-v0.2.3-alpha.4 -- packages/experimental/environment-ssh/tests
git -C $repo grep -rn 'ptc-runtime/state-lost' dsh-v0.2.3-alpha.4 -- packages/core/tool-registry-ptc/src

# 锚点
git -C $repo grep -n 'data-plugin-config' dsh-v0.2.3-alpha.4 -- packages/client/ui-plugin-manager/src/client/PluginManagerPage.tsx
for f in packages/core/session/src/types.ts docs/persistence-catalog.md packages/skill/skill/src/index.ts; do \
  echo -n "$f "; git -C $repo rev-parse dsh-v0.2.3-alpha.3:$f | cut -c1-12; git -C $repo rev-parse dsh-v0.2.3-alpha.4:$f | cut -c1-12; done

# npm 态
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json   # alpha=0.2.3-alpha.4；latest=next=0.2.2-rc.5
```

---

## 时间线定位

- 0.2.3 线：[`alpha.1`](../v0.2.3-alpha.1/README.md)（跨线重组车，声明 Node 地板）→ [`alpha.2`](../v0.2.3-alpha.2/README.md)（运行时统一车，近空 bump）→ [`alpha.3`](../v0.2.3-alpha.3/README.md)（客户端运行时换代：React 19 + 包根→`/client`）→ **`alpha.4`（本车，Session 数据层拆包 + Cordis 派发语义）**。
- **断代节奏**：0.2.1 线在 alpha.3 释放编排/客户端符号换代，0.2.2 线在 alpha.3 释放功能段，0.2.3 线是 **alpha.3 换运行时、alpha.4 换会话数据层**——即「大线第一车动客户端装配、第二车动服务归属」。跨线闸门 blob 至此**仍零 diff**——`2e4ca5736a77` 在 **11 个 tag 连续同一**（0.2.2 线七车 alpha.2/alpha.3/rc.1–rc.5 + 0.2.3 线四车 alpha.1–alpha.4）。
- **下一车观察点**：`dsh-session` 里剩下的**纯类型**面（`SessionEventMap` 等）是否继续下沉；`/client`「暂时保留、后续收缩」的值导出何时削减；`experimental/*`（environment/im/session-auto-resume/tool-environment）是否从实验区毕业进稳定缝。
