# DSH 0.4.0-alpha.2 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.4.0-alpha.2`（`22f5e5ba5fe4990824a6d5101e75d752763d9ac0`，commit date 2026-12-26 04:53:28 UTC / 12:53:28 +08，tag commit 标题 `perf(ui-session-panel): stop docking selectors from searching the whole transcript (#11198)`）
> **npm 状态（2026-12-27 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.5**、`alpha` = **0.4.0-alpha.3**、`next` = **0.4.0-rc.1**（三个 0.4.0 tag 的通道态见本页/alpha.3/rc.1 时间线；本页不把当前 dist-tag 当成 alpha.2 发布当天的历史值）
> **性质**: **0.4.0 线内第二车（0.4.0-alpha.1 → 0.4.0-alpha.2）——功能面大车**：新增 Session 搜索独立服务与新包（`session-search` / `session-search-sqlite`、缝 `ctx.sessionSearch`）、Forge 拆成六个子服务（缝 `ctx.forge.actions/code/discussion/review/status/viewer`）、Timer 服务改键 `std:timer`、PTC 模式收敛到 `scoped-repl`、Agent 创建改走 `ctx.agents.create()`、Workspace Files 显式 `WorkspaceLocation`、Workspace `session-stop` 改传 `sessionIds`、Team 模式默认值持久化、`client-commands` / `input-trigger` 服务拆包、CUA 预构建 helper、Conversation 滚动标记/宽度变量调整、compaction 压力触发公式换代。\*\*闸门 blob 仍 `2e4ca5736a77`（第 19 个连续同 blob tag），会话格式仍 4；上界已是 `<0.5.0-0` 不用再动。**
> **统计**: 2447 files / +54553 / −39509（`git diff --shortstat alpha.1 alpha.2`）。包清单 `packages/**/package.json` **450 → 457（+7 新增 / −0 删除）**；sync 二级窄口径 441 → 448。文件数里含大量测试/fixture/snapshot 与 locale，不要用文件数判车大小。

---

## 关键事实

| 面 | alpha.1 → 0.4.0-alpha.2 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，第 **19** 个连续同 blob tag）；上界保持 `<0.5.0-0`，枚举式 `engines.dsh` 需补 `0.4.0-alpha.2` 一行 |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts:93`） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1`（`package.json` blob 变仅因 `version` 串） |
| 根 `package.json` `version` | `0.4.0-alpha.1` → **`0.4.0-alpha.2`** |
| `docs/capability-seams.md` | **缝 141 → 148（+7 / −0）**：+`ctx.forge.actions`、`ctx.forge.code`、`ctx.forge.discussion`、`ctx.forge.review`、`ctx.forge.status`、`ctx.forge.viewer`（皆 `service`，owner `experimental-forge`）、+`ctx.sessionSearch`（`seam`，owner `session-search`，由 `session-search-sqlite` 提供）；`ctx.forge` 本体仍在（描述收窄为「Providers register here」），`ctx.sessionQuery` 仍在（描述改引 `ctx.sessionSearch`） |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **槽 160 → 161（+1 / −0）**：+`conversation.input.reference.icon`（**keyed / session**，装饰性 draft reference 图标，key = source 名；ownerProps 为 `reference` / `size` / `className`，由 `conversation.composer.bar` 的入口挂载时声明，open key 域无占用者、replaceRisk none）。同车非计数变化：`shell.overlay` 的 occupant 新增 `client-ui-plugin-recommendations FailureToast id 'plugin-recommendations.failure'`；`sidebar.workspaces` 的 ownerProps 新增 `collapsed: boolean`（「Whether the sidebar is closed, including a drawer that retains its wide layout」） |
| `docs/persistence-catalog.md` | **event 66 → 66（无增删）**，但 **11 个 event 的 SHA-256 换值**：`agent/inbox/spliced`、`assistant/attempt`、`assistant/message`、`compaction/summary`、`developer/message`、`session/title-llm-request`、`system/message`、`team/message/queued`、`tool/ptc-dispatch`、`tool/result`、`user/message`（另多个共享 payload 类型 SHA 重算；catalog 文本除 SHA/anchor 外无字段级改动） |
| `packages/client/ui-primitives/src/client/index.ts` | **零 diff**（导出面仍 224 个名） |
| `packages/llm/llm/src/error.ts` | **零 diff**（错误码集合 54 个不变） |
| `packages/settings/settings/src/index.ts` | **零 diff**（blob `0e6d232335c9` 不变） |
| `docs/tool-catalog.md` | **工具包行 37 → 37**；唯一行改动：`@deepseek-ai/dsh-tool-session-query` 的 Requires 增加 `ctx.sessionSearch` |
| `docs/upgrade-guide/` | **318 → 333（+15 / −0）**：`v0.4.0-alpha.1/compaction-pressure-trigger`（1 篇，挂上一车目录、落地本车）+ `v0.4.0-alpha.2/` 下 14 篇（见下 §3） |
| 包结构（全量 `packages/**/package.json`） | **450 → 457（+7 / −0）**：`@deepseek-ai/dsh-client-commands`（`client/commands`）、`@deepseek-ai/dsh-client-input-trigger`（`client/input-trigger`）、`@deepseek-ai/dsh-session-search`（`session-search/session-search`）、`@deepseek-ai/dsh-session-search-sqlite`（`session-search/session-search-sqlite`）、`@deepseek-ai/dsh-typert-api-extractor`（`typert/api-extractor`）、`@deepseek-ai/dsh-util-text-detection`（`util/text-detection`）、`@deepseek-ai/dsh-util-text-secrets`（`util/text-secrets`） |
| `PluginManagerPage.tsx/.module.css` | **零 diff**；DOM 锚仍 `578 / 629 / 861 / 866` |
| vendor | **全族 `*-alpha.3` → `*-alpha.4`**（cordis `4.2.2-alpha.3` → **`4.2.2-alpha.4`**，cosmokit `1.10.2-alpha.4` 等）。**有实质源码改动**：`vendor/cordis/src/{context,fiber,reflect}.ts` +92 行——新增 `ctx.fiber.signal`（fiber 卸载时中止的 `AbortSignal`）、`ctx.fiber.task(cb)`（挂到 fiber 的活动任务，卸载时等待 settle，非运行态抛 `INACTIVE_EFFECT`）、`ctx.reflect.namespace(name)` 与 `Namespace` 类型（`ctx.std` 暴露 `std:*` 服务）；`vendor/timer/src/index.ts` 服务键 `timer` → `std:timer` |
| 其他零 diff 面 | `locale`、`settings`、`primitives`、`errors`、`skill-seam`（`packages/skill/skill/src/index.ts`）、`plugin-manager-dom`、`vendor/cordis/src/context.ts` 的 `ctx.root` 形态（**仍是 symbol-only `ctx[Context.root]`**，不是 property） |

---

## 核心变更（按对第三方插件作者的杀伤半径排序）

### 1. 🔴 Timer 服务改键 `timer` → `std:timer`，Cordis 新增 namespace 访问器

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/cordis-std-timer/guide.md`；源码 `vendor/cordis/src/{context,reflect,fiber}.ts`、`vendor/timer/src/index.ts`。

- 关联服务键现为 **`std:timer`**：读服务改 **`ctx.std.timer`**（或 `ctx.get('std:timer')`），**`ctx.timer` 已不存在**；`inject`/`ctx.inject()`/`ctx.get()`/`ctx.provide()`/`ctx.isolate()`/`ctx.intercept()` 里的 `'timer'` 全部换成 `'std:timer'`。Loader 行 `id: timer` 可保留。
- `ctx.timeout()`/`ctx.interval()`/`ctx.throttle()`/`ctx.debounce()` 以及废弃别名的 `ctx.setTimeout()`/`ctx.setInterval()` **仍留在 `ctx` 上**，但调用方必须 `inject: ['std:timer']`。
- 包仍是 `@deepseek-ai/cordis-plugin-timer`，导入 `TimerService` 类型不变。
- Cordis `4.2.2-alpha.4` 新增：`ctx.std`（`Namespace<this,'std'>` 访问器）、`ctx.reflect.namespace(name)`（暴露 `ctx[name][key]` → `name:key` 服务，返回 disposer）、`ctx.fiber.signal`（fiber 开始卸载时 abort 的 `AbortSignal`）、`ctx.fiber.task(callback)`（活动任务登记，卸载时等 `allSettled`；fiber 非运行态抛 `CordisError('INACTIVE_EFFECT')`）。这三项是**加性 API**，但 `timer` 这处是**硬断裂**（旧写法不报错地取不到服务，plugin 不激活）。

### 2. 🔴 Forge 拆成六个域子服务；六个方法改名；`findByHead` 由 reject 改 resolve failure

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/forge-service-domains/guide.md`。

| 子服务（`inject` 里要同时列 `forge` 与对应子键） | 方法 |
|---|---|
| `ctx.forge.status` | `watch`、`watchBrief`、`latest`、`refresh`、`expectChange`、`fetchChecks` |
| `ctx.forge.actions` | `markReady`、`merge`、`changeState`、`setAutoMerge`、`updateBranch`、`rerunChecks`、`requestReviews`、`reviewerCandidates` |
| `ctx.forge.code` | `diff`、`fileText`、`fileUrl`、`mergeBase`、`commits`、`compare` |
| `ctx.forge.review` | `read`（原 `readReview`）、`write`（`writeReview`）、`submit`（`submitReview`）、`viewedFiles`、`setViewed` |
| `ctx.forge.discussion` | `readDescription`、`readActivity`、`addComment` |
| `ctx.forge.viewer` | `sources`（原 `viewerSources`）、`list`（`listForViewer`）、`count`（`countForViewer`） |

- `register`、`describe`、URL 映射、`findByHead`、`readiness` 仍留在 `ctx.forge`。`forgePanel` Remote 方法名不动。
- 子键要在 `inject` 里列（如 `['forge','forge:status','forge:review']`），未列读取即抛。**迁移**：所有 `ctx.forge.<被搬走的方法>(…)` 改成对应子服务调用。
- `ForgeProvider` 成员按同名六组重排：`status`/`actions`/`code` 必需；`review`/`discussion`/`viewer` 及嵌套组（`status.briefs`、`actions.reviewers`、`code.history`、`review.viewed`）没有成员时可省。方法里的 `this` 是**组对象**而非 provider。
- `findByHead`（provider 与 `ctx.forge` 两侧）不再 reject：对未服务的 host、拒绝、超时、不可读答案改为 **resolve 成 `ForgeFailure` `{ code, message }`**；无 provider 抛 `ForgeError` 码 **`FORGE_PROVIDER_UNAVAILABLE`**，参数被 provider 拒绝抛 **`FORGE_INVALID_ARGUMENT`**。调用方先判 `'code' in found`。

### 3. 🔴 新 Session 搜索服务 `ctx.sessionSearch` 与两个新包；移除单次 `session/search` Remote；模型搜索工具参数换血

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/session-search-service/guide.md`、`session-search-remote-stream/guide.md`。

- 新包 `@deepseek-ai/dsh-session-search` + `@deepseek-ai/dsh-session-search-sqlite`，新缝 **`ctx.sessionSearch`**；base 与 Web bundle 默认带 `session-search-sqlite` 行。它读 profile 的 Session 持久化（**含默认 JSONL 存储**，不再需要 SQLite 全文索引），索引缓存落在 `<DSH home>/cache/session-search/`；查询按 case folding 后的**子串**匹配（词片段、数字、CJK 都能中）。`session-query-sqlite` 的 `openAt` 设置**不再影响搜索**。
- 模型搜索工具 `session_search` / `session_event_search` 的参数**删除** `availability`、`event_types`、`event_surfaces`、`surfaces`；新增可选 **`fields`** 列表（`titles` / user prompts / responses / thinking / tool calls / tool results 等）。
- 调用方：侧栏搜索与 experimental `tool-session-query` 改为经 `ctx.sessionSearch`（`docs/tool-catalog.md` 的该行 Requires 已增 `ctx.sessionSearch`）。
- **Remote 断裂**：一元端点 **`session/search` 已删**（`ctx.remote.session.search({query})` 调用失败，role 只列它不再授权搜索）。改遍历 **`session/searchStream`**：`ctx.remote.session.searchStream({ query, archived: 'include' }, signal)`，收每个 `matches` 帧的 `items`，以最后一个 `done` 帧读 `hasMore`/`available`/`complete`；remote-access role 的 `global` 与 `session` 两处都改列 `session/searchStream`。

### 4. 🔴 Node PTC runtime 只保留 `scoped-repl`；三个配置键与 `./configuration` 子路径删除

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/ptc-remove-execution-mode/guide.md`。

- `@deepseek-ai/dsh-ptc-runtime-node` 不再有 `executionMode`、`scriptPersistence`、`replScoped` 三个配置键（非默认值被 `NodeConfig`/`CuaConfig` 拒绝；旧默认 `persistent-in-memory` / `false` / `true` 作为 no-op 接受），且**删除 `@deepseek-ai/dsh-ptc-runtime-node/configuration` 导出与 `resolvePersistentExecution`**。始终按严格 `scoped-repl`（`retainsState: true`）执行。
- 跨调用状态保持改看 `PtcRunRequest.stateOwner`：`run_code` 的常驻策略调用传 Agent（每个活 owner 一个进程，默认 V8 heap 512 MiB、无空闲过期）；一次性沙箱升级与共享活动 PTC runtime 下的嵌套常驻调用不传 `stateOwner`，用临时进程且**不继承**外层保留变量。
- 语法语义漂移：旧 `per-call` 的顶层 `return`（现被拒）、`vm-script` 的非严格脚本、`replScoped: false` 下的 `_`/`_error` 都不再可用——需改 `run_code` 程序/fixture。
- `@deepseek-ai/dsh-cua` 的 `CuaAccess.ptcConfiguration()` 现返回 `{ persistent }`，**去掉 `writable`**；`enablePersistentPtc()` 在 `ptcRuntime` 缺失或非持久时直接拒绝，不再改 profile 配置。

### 5. 🔴 Agent 创建改经 `ctx.agents.create()`（`ctx.agentLoop.create` 删除）

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/agent-loop-create/guide.md`。

- `@deepseek-ai/dsh-agent-loop` 不再暴露 `ctx.agentLoop.create()`。迁移：`inject` 加 `agents`（`dsh-agent-loop` 仍需挂载以注册默认工厂）；`const agent = await ctx.agentLoop.create(id, options, meta)` → `const handle = await ctx.agents.create({ sessionId: id, agentOptions: options, meta })`，Agent 从 `handle.agent` 取；`await handle.dispose()` 后 `ctx.agents.get(id)` 应返回 `undefined`。可选参数没传的省略。

### 6. 🔴 Workspace Files 显式 `WorkspaceLocation`；`officeKit.render` / `officePreview.open` 改绝对路径

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/explicit-hostid-workspace-files/guide.md`。

- `workspaceFiles` 六个 RPC（`read`、`readBytes`、`stat`、`changes`、`list`、`search`）改为 `(sessionId, location: WorkspaceLocation, ...)`，`location = { path, hostId? }`，`location.path` **必须绝对**（`readBytes` 相对路径时 `options.baseFile` 也要绝对）。
- `WorkspaceFileScope` **删除 `workspaceRoot`**，改为 `roots`（`{ host, rootDir }` 绑定列表，同时做 host 选择与目录围栏）；Host 侧改 inspect `scope.roots`。
- `sessionFileAddress`/`fileAddressFor` 接受可选 `hostId`，编码进 `dsh-resource://file/session/<sessionId>/<path>?host=<hostId>`；`ContextMenuTargetMap['file'|'directory'|'image']` 对远端执行主机要传 `hostId`。`workingDirectoryHost` 只从打开的 Session binding 读，列表行不再带。
- `officeKit.render` / `officePreview.open` 拒绝相对路径（`gateway/bad-request`），并要 `WorkspaceFileScope` 含本地 root；remote-only Session 分别失败为 `document-render/failed`（`reason: 'unavailable'`）与 `workspace-file/host-not-authorized`。

### 7. 🔴 `workspace/session-stop` 改传 `{ sessionIds }`；永久删除也派发；job kill 理由改 `session stopped`

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/workspace-session-stop-session-ids/guide.md`。

- `@deepseek-ai/dsh-workspace` 的 `workspace/session-stop` 事件负载由 `SessionActivityRequest { sessionId }` 改为 **`SessionStopRequest { sessionIds }`**。归档（`stopActivity: true`）派发单元素数组；永久删除在取写锁前按根优先一次性派发删除集全集，最多等 `deleteReleaseTimeoutMs`。
- 监听方逐 id 停掉工作并释放每会话资源（Agent handle 等）；超时会让删除失败。**不能再区分归档与删除**。job registry 的 kill 理由从 `session archived` 改为 **`session stopped`**。

### 8. 🟡 Subagent 本地 fork 继承范围扩大；预设锁定更早

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/subagent-fork-step/guide.md`。

- 本地 fork（`provider: 'fork'`）继承到调用 `ctx.subagents.startActivation()` 时已记录的全部事件（**排除进行中的 step**），即使父还在第一轮之前或空闲；继承日志可能含 queued input（子不会处理）。用 `session.inheritedEventCount` 找子的自有事件。
- 一旦继承到记录预设的 `turn/start`（哪怕还没第一步），子的 `ctx.agentPresets.select()` 就以 **`agent-preset/locked`** 拒绝；要自己的 preset 用 `provider: 'spawn'` + `agentPreset` + 自包含 `prompt`。

### 9. 🟡 Team 模式记忆默认值；`TeamService.Config()` 返回值形态变化

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/team-menu-default/guide.md`。

- 模型/推理菜单的 Agent teamwork 开关**同时写 `agent-team.defaultEnabled`** 作为新 root Session 的默认（重启后仍生效），不再只改当前 Session 树。
- `TeamService.Config(raw)` 返回的配置里 `defaultEnabled` 是**活引用**（`resolved.defaultEnabled.get()` 读当前布尔）；类型用 `ReturnType<typeof TeamService.Config>` 或从 `@deepseek-ai/dsh-agent-team` 导出的 `Config`，别写 `ConstructorParameters<…>`（两者构造入参仍是 raw config，`defaultEnabled?: boolean` 仍收）。

### 10. 🟡 Web 组合与客户端面拆包：`client-commands`、`input-trigger` 服务需单独挂行

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/client-commands/guide.md`、`input-trigger/guide.md`、`conversation-scroll-marks/guide.md`，以及挂 `v0.4.0-alpha.2/` 的 `transcript-width-variables`（**该篇指南在 alpha.3 才落地**）。

- **`@deepseek-ai/dsh-client-ui-commands`** 不再定义/提供 `ctx.commandUi`，改为从 **`@deepseek-ai/dsh-client-commands/client`** 导入定义。自定义 Web 组合要新增依赖 `@deepseek-ai/dsh-client-commands` 并放一行 `id: client-commands` / `name: '@deepseek-ai/dsh-client-commands'` 在 `ui-commands` **之前**（两行都要留，定义本身不提供 `ctx.commandUi`）。`ctx.commandUi.popupFor(scope)` 现在只暴露 `dismiss()`。标准 Web bundle 已两行齐全，无需改。
- **`@deepseek-ai/dsh-client-ui-input-trigger`** 不再提供 `inputTriggers`；自定义组合要并列 `@deepseek-ai/dsh-client-input-trigger`。值导入 `InputTriggerService`/`InputTriggerController` 改从 `@deepseek-ai/dsh-client-input-trigger/client`。
- **`conversation.view` 滚动标记**：`data-conversation-overscroll`、`data-conversation-scroll-anchor` 现在**只对 scrollport**（View 最近的 `[data-conversation-scroll]` 祖先）生效，写在 View 内部元素上无效——在 layout effect 里 `element.closest('[data-conversation-scroll]')` 设属性、cleanup 时移除。**`data-conversation-composer-overlay` 已删除**；替代 CSS 写在 View 根元素（`z-index:1; flex:1 1 0; min-height:0; margin-block:1px calc(-1*var(--dsh-composer-height,152px)); overflow:hidden`），并去掉 `height:100%`。
- **`--dsh-chat-content-width` / `--dsh-composer-card-max-width`**（alpha.3 落地）：Chat transcript 的消息列现在**重置**这两个变量，列内 `conversation.chat.node` 等渲染器的 `var()` 取 fallback 或无 fallback 的声明被丢弃。迁移：宽度用 `100%`；跟用户气泡的 cap 用 `min(var(--dsh-chat-bubble-max-width, calc(748px * 0.702)), 82%)` 或其它比例百分数。composer/dock/hero/`conversation.chat.aside`/其它 View 不受影响。

### 11. 🟡 CUA helper 改为预构建；两个设置被接受但忽略

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/cua-helper-build/guide.md`。

- macOS/Windows provider 激活时不再源码编译 helper，改加载构建期选定的预构建 helper；安装包用自带 helper。`buildTimeoutMs`、macOS `sourceSigning` **保留在 profile 也不报错但无效**；`@deepseek-ai/dsh-cua/native-build` 不再导出 `buildNativeExecutable`（改在启动前跑构建步）。
- macOS 开发把 `sourceSigning.identity`/`keychain` 挪到环境变量 **`DSH_CUA_SIGNING_IDENTITY` / `DSH_CUA_SIGNING_KEYCHAIN`**（绝对路径）；`official` macOS 构建两者必需。源码 checkout 先 `pnpm run build:artifacts` 或只重建 helper `pnpm run build:native-cua`；WSL 显式挂 Windows provider 要给 `helperPath` 绝对路径。`DSH_SKIP_CUA_HELPER_BUILD=1` 构建后要 unset 重建或给 `helperPath`。

### 12. 🟡 compaction 压力触发公式换代（指南挂 `v0.4.0-alpha.1/` 目录、落地在 alpha.2）

官方指南 `docs/upgrade-guide/v0.4.0-alpha.1/compaction-pressure-trigger/guide.md`。

- `@deepseek-ai/dsh-compaction-basic` 的自动压缩起点由 `floor(min(W×thresholdRatio, W − O − headroomTokens))` 改为 **`floor(min(W × thresholdRatio, W − headroomTokens))`**（不再扣请求输出上限 `O`），默认 **`thresholdRatio` 0.9、`headroomTokens` 32768**（旧 0.8 / 65536）。默认 DeepSeek 路由（1,048,576 窗口 / 256,000 输出上限）从 727,040 推迟到 **943,718** token 才压缩。
- `maxTokens`（摘要输出上限）跟配置的 `headroomTokens` 走、否则默认 65536。未显式设 `summarizationProvider`/`summarizationModel` 时触发点必须给摘要留够 `minSummaryTokens`（`min(maxTokens, room − margin)`，`room = W − trigger`，`margin = min(32768, room ÷ 4)`）；否则第一次请求后的下一步只记一次 `step compaction failed: compaction-basic: <provider>/<model> compacts at … tokens …` 并跳过该模型自动压缩，切模型则 `MODEL_SWITCH_COMPACTION_FAILED`。`headroomTokens < 21846` 且由它决定触发点时，除非 `maxTokens`/`minSummaryTokens` ≤ 四分之三 headroom，否则校验失败。
- 想保留旧行为：`thresholdRatio: 0.8`、`headroomTokens: 321536`（= 65536 + 256000）、`maxTokens: 65536`。小模型 `modelPolicies` 要满足 `ceil(minSummaryTokens × 4 ÷ 3) ≤ W − trigger`。
- 同批修改了 `docs/upgrade-guide/v0.3.0-rc.4/compaction-summary-output-room/guide.md` 的数值描述（默认 `headroomTokens` 65536→32768、约 43,000→约 10,000 余量、触发点不足改为模型首次使用时被拒），**指南文件改动不算新篇**。

---

## 行为对照（alpha.1 / 0.4.0-alpha.2）

| 操作 | 0.4.0-alpha.1 | 0.4.0-alpha.2 |
|---|---|---|
| `inject: ['timer']` + `ctx.timer.setTimeout` | 激活、可用 | **不激活**；改 `std:timer` + `ctx.std.timer` |
| `ctx.forge.watch(...)` / `readReview` / `viewerSources` | 可用 | **不存在**；改 `status.watch` / `review.read` / `viewer.sources`，并 inject 子键 |
| `ctx.forge.findByHead(...)` host 不服务 | reject | **resolve `ForgeFailure {code,message}`** |
| `ctx.remote.session.search({query})` | 一元端点可用 | **端点已删**；改 `searchStream` 迭代 `matches`/`done` |
| `ctx.agentLoop.create(...)` | 返回 Agent | **方法已删**；`ctx.agents.create({...})` 返回 handle，取 `handle.agent` |
| `workspaceFiles.read(sessionId, path, ...)` | 接受 | 改 `(sessionId, { path, hostId? }, ...)`，路径必须绝对 |
| `workspace/session-stop` 负载 | `{ sessionId }` | **`{ sessionIds }`** |
| `ctx.ptcRuntime` 配 `executionMode: 'vm-script'` | 可用 | **被配置校验拒绝**；只走 `scoped-repl` |
| `@deepseek-ai/dsh-ptc-runtime-node/configuration` | 可导入 | **子路径/导出已删** |
| `conversation.input.reference.icon` 槽 | 不存在 | **keyed/session，可注册** |
| `ctx.forge.status` 等子缝 | 不存在 | **存在（需 `inject: ['forge', 'forge:status', ...]`）** |
| `ctx.sessionSearch` | 不存在 | **存在**（`session-search-sqlite` 行提供） |

---

## 数据面速查

- **缝 141 → 148（+7 / −0）**：`forge.actions`、`forge.code`、`forge.discussion`、`forge.review`、`forge.status`、`forge.viewer`、`sessionSearch`。计数口径：`docs/capability-seams.md` 表行 `^\| .ctx`。
- **槽 160 → 161（+1）**：`conversation.input.reference.icon`；另 `shell.overlay` 增 `plugin-recommendations.failure` occupant、`sidebar.workspaces` 增 `collapsed` ownerProp。
- **持久化 66 → 66**；11 event SHA 换值（§关键事实表列出）。事件名集合与 payload 字段文本不变，**只有 SHA 与共享类型 SHA 变**——按 SHA 白名单解析 JSONL 的工具要重算/更新白名单。
- **primitives / errors / settings / locale / skill 包 / DOM 行号**：零 diff。
- **包 450 → 457**（+7 / −0；sync 窄口径 441→448）；**工具包行 37**；**指南 318 → 333**；**vendor `4.2.2-alpha.4` 家族**。
- **npm（2026-12-27 实测）**：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、`next`=0.4.0-rc.1。

---

## 未核实项（PENDING，不编数）

- 所有行为结论来自 tag 间 `git diff`、源码计数与 15 篇官方指南文本，**真机/端到端未实测**（Timer 改名后插件不激活、Forge 子服务注入、session-search 流式帧、PTC scoped-repl、workspaceFiles 远端路径、Team 默认值重启保持等）。
- 浅克隆（`--depth=1` 逐 tag）：alpha.1↔alpha.2 tag 间 diff 可用，**本车内部 commit 数不可考**。
- `session-search-sqlite` 的索引格式/缓存文件细节、`typert/api-extractor` 的对外 API 未逐条析卡。
- 11 个 event SHA 换值的根因只确认为「共享类型/生成输入变化」，未逐个反查生成源。

---

## 复核命令

```bash
R=dsh-v0.4.0-alpha.1; T=dsh-v0.4.0-alpha.2
git -C $repo rev-parse $T                                      # 22f5e5ba5fe4990824a6d5101e75d752763d9ac0
git -C $repo diff --shortstat $R $T                            # 2447 files / +54553 / -39509
git -C $repo show $T:packages/boot/app-boot/src/plugin-compatibility.ts | sha256sum   # 2e4ca5736a77…（第 19 个连续）
git -C $repo show $T:packages/core/session/src/types.ts | grep -n 'SESSION_FORMAT_VERSION ='   # :93 = 4
git -C $repo show $T:package.json | grep -A2 '"engines"'       # ^24.22.3 || >=26.13.1
git -C $repo show $T:docs/capability-seams.md | grep -cE '^\| .ctx'      # 148（$R: 141）
git -C $repo show $T:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -c "^    key: '"   # 161（$R: 160）
git -C $repo ls-tree -r --name-only $T -- docs/upgrade-guide | grep -c '/guide\.md$'   # 333（$R: 318）
git -C $repo ls-tree -r --name-only $T -- packages | grep -c '/package\.json$'         # 457（$R: 450）
git -C $repo show $T:vendor/cordis/package.json | grep -m1 '"version"'                 # 4.2.2-alpha.4
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json       # 2026-12-27 实测见上
```

---

## 时间线

- `2026-12-26 04:53:28 UTC / 12:53:28 +08` — `dsh-v0.4.0-alpha.2` tag（`22f5e5ba5f`）
- `2026-12-27` — 本页建档（0.4.0 线第二车；基线 `dsh-v0.4.0-alpha.1`）
- `2026-12-27` — npm 实测：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、`next`=0.4.0-rc.1
