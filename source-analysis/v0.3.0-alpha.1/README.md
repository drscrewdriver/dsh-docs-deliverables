# DSH 0.3.0-alpha.1 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.3.0-alpha.1`（`741a7ae1a55f760398cf93ae3fd9dbd97cb07e90`，2026-12-11 20:59:15 +08，PR #10340）
> **npm 状态**: **现 `alpha` 标所指**（0.3.0-alpha.1）；`latest`/`next` 未动（仍 0.2.2-rc.5，稳定通道仍在 0.2.2 线尾）
> **性质**: **执行宿主（exec-host）重命名车 + Session 状态层上移车**——`environment*` 全族改名 `exec-host*`（包名/插件 id/Cordis 缝/错误码/持久字段/投影名/daemon 路径全换）；Session 的 State Map 从 `sessionProjections` 迁入 `ctx.sessionData`（`evaluateState` 与投影 checkpoint 六方法删除）；Agent 创建改 `ctx.agents`（`agent-loop` 的声明式 `agents` 配置**删除即校验失败**）。**闸门 blob 与 `SESSION_FORMAT_VERSION` 仍零换挡**，断裂全在「命名空间归属与调用形态」。
> **统计**: 744 commits，`git diff --stat dsh-v0.2.3-alpha.4 dsh-v0.3.0-alpha.1` = **3763 files changed, +156644 / −34699**

---

## 关键事实

| 面 | alpha.4 → 0.3.0-alpha.1 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`，第 **12** 个连续同 blob tag） |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts`，blob `07afd79c6f1b` → `39237f1b4d80`；另新增 `SQLITE_SESSION_FORMAT_VERSION = 4`） |
| 根 `engines.node` | **保持 `^24.22.3 \|\| >=26.13.1`**（`package.json`） |
| `docs/capability-seams.md` | **缝名 +6 / −3**（136 → 139）：新增 `cuaCompanionLauncher`、`deviceHub`、`execHostOption`、`execHosts`、`rewind`、`toolExecHosts`；移除 `environmentOption`、`environments`、`toolEnvironments` |
| `slot-catalog.ts` | **key +5 / −0**（144 → 149）：`conversation.chat.selection-actions`、`conversation.session.panel.activity.item.{content,details,status}`、`devtools.bottom.tab` |
| 包结构 `packages/**/package.json` | **包总数 435 → 445**（+18 / −8；`packages/` 下 `package.json` 全量 444 → 454，同 +18/−8） |
| `docs/upgrade-guide/` 主题 | **255 → 277**（+22，**全挂 `docs/upgrade-guide/v0.2.3-alpha.4/` 目录**） |
| `docs/persistence-catalog.md` | blob `5e8fff0d65ed` → `f86a932f8c82`（+250/−147）；**7 个 SHA 换值**：`SessionHeader`、`JsonlHeaderLine`、`user/message`、`developer/message`、`agent/inbox/spliced`、`session/title-llm-request`、`workspace-root/change` |
| `packages/skill/skill/src/index.ts`（`ctx.skills` 注册面） | blob `25218a8484df` → `963215039749`（事实未变） |
| `packages/settings/settings/src/index.ts` | blob `1fbcacce58de` → `0e6d232335c9`（事实未变） |
| `vendor/cordis/src/context.ts` | **零 diff**（`5cbb27d6c6ed` 两侧同） |
| 插件详情页 DOM 锚 `data-plugin-config` | 行号 **708 / 758 / 894 / 900**（与 alpha.4 相同，本车未漂） |
| `packages/client/ui-primitives/src/index.ts` | **仍不存在**（`src/` 只有 `client/` + stub `index.js`；alpha.3 的「包根 → `/client`」纪律继续有效） |

---

## 核心变更

### 1. 🔴 执行环境 → 执行宿主（`environment*` → `exec-host*`）全族改名

官方指南 `v0.2.3-alpha.4/exec-host-rename/`。这是本车**波及面最广**的一处：包名、插件 id、Cordis 缝、错误码、持久字段、投影名、daemon 路径同时换。

| 面 | 旧（≤alpha.4） | 新（0.3.0-alpha.1） |
|---|---|---|
| 包 | `@deepseek-ai/dsh-environment` | `@deepseek-ai/dsh-exec-host` |
| 包 | `dsh-environment-local` / `-ssh` / `-ssh-config` | `dsh-exec-host-local` / `-ssh` / `-ssh-config` |
| 包 | `dsh-tool-environment` | `dsh-tool-exec-host` |
| 包 | `dsh-client-ui-environment` | `dsh-client-ui-exec-host` |
| 包 | `dsh-fs-env` | `dsh-fs-exec-host`（`ExecHostFiles`） |
| 缝 | `ctx.environments` / `ctx.environmentOption` / `ctx.toolEnvironments` | `ctx.execHosts` / `ctx.execHostOption` / `ctx.toolExecHosts` |
| 事件 | `environments/change` | `exec-hosts/change` |
| 错误码 | `ENVIRONMENT_*`、`ENVIRONMENT_SSH_*` | `EXEC_HOST_*`、`EXEC_HOST_SSH_*`（实测 18 个码） |
| 错误类 | `EnvironmentUnsupportedError` / `EnvironmentUnavailableError`（`ENVIRONMENT_UNSUPPORTED` / `ENVIRONMENT_UNAVAILABLE`） | `HostUnsupportedError` / `HostUnavailableError`（`HOST_UNSUPPORTED` / `HOST_UNAVAILABLE`） |
| 工具契约 | `ToolDefinition.environment` / `exec.environment` | `ToolDefinition.host` / `exec.host`（`ToolHostMode` / `ToolHostTarget`） |
| 工具 API | `ctx.tools.setEnvironments` | `ctx.tools.setHosts` |
| 持久字段 | `workspace-root/change` 的 `data.environment` | `data.host` |
| 投影 | `workingDirectoryEnvironment` / `toolEnvironment` | `workingDirectoryHost` / `toolExecHost` |
| SSH daemon 路径 | `~/.cache/dsh/environment/daemon-1.js` | `~/.cache/dsh/daemon/daemon-1.js` |
| SSH known_hosts | — | `$DSH_HOME/state/exec-host-ssh/known_hosts` |

- **组合行写旧包名 = 装载失败**（`dsh-client-ui-environment` 还出现在 profile `dsh.profile.bundles` 里，需同改）。
- **`workspace-root/change` 载荷同时加字段**：新增可选 `host?: { id: string, cwd: string }`——「非本地执行宿主 + 其上相对路径解析基准」；**无 `host` = 选本地宿主**（Host move 把工具调用拉回本地）。这是该 event SHA 换值的主因。
- **旧 Session 的远程环境选择不再沿用**：以前选过 remote environment 的 Session 要新建或重选执行宿主。
- **工具面实证（`docs/tool-catalog.md` +29/−8）**：工具包 `dsh-tool-environment` → **`dsh-tool-exec-host`**；注册的工具由 `change_host` 一个变成 **`change_host` + `list_host`**；`allowHostSwitch: true` 同时注册两者、关掉则**两个都不注册**；`change_host` 的 `host` 参数描述追加「Use list_host to find host names.」，原先写死在描述里的「Available hosts: "local" (Local machine).」**整句删除**（宿主名改为运行时查）。按工具名做 `restrict({deny})` / preset `allow` 的清单要补 `list_host`，否则模型查不到宿主名。

### 2. 🔴 Agent 创建改 `ctx.agents`；`agent-loop` 声明式 `agents` 配置删除

官方指南 `v0.2.3-alpha.4/{agent-creation-registry,declarative-agent-config}/`。

| 旧 | 新 |
|---|---|
| `AgentLoop.createAgent(ownerCtx, options)` | `ownerCtx.agents.create(options)`（`:192` 工厂注册，`:472` 已转 private） |
| `AgentLoop.resume(ownerCtx, options)` | `ownerCtx.agents.resume(options)` |
| `AgentLoop.createFromData(ownerCtx, data, options)` | `ownerCtx.agents.createFromData(data, options)` |
| `ctx.agentLoop.create(id, options?, meta?)` | **保留**（内部走 `ctx.agents.create()`） |
| `CONFIGURED_AGENT_IDENTITIES_KEY` / `LauncherAgentIdentity` / `ConfiguredAgentIdentities` / `ctx.configuredAgentIdentities` | **全删**（launcher 身份机制退场） |
| `agent-loop` 的 `config.agents[]` | **删除**；`maxParallelToolCalls` 成为唯一配置字段 |
| 事件 `agent-loop/config-start-failed` | **删除** |

- **`agents:` 行还在 = 配置校验失败**（含空 `agents: []`）——profile / overlay / `--patch` 都要清。
- 服务名实测：`packages/core/agent/src/index.ts:304` `super(ctx, 'agents')`。
- 要「固定身份、首次创建、之后恢复」→ 捕获 `@deepseek-ai/dsh-session-persistence` 的 `SessionPersistenceNotFoundError` 再 create；`handle.dispose()` 挂 `ctx.effect()`。

### 3. 🔴 Session State Map 迁入 `ctx.sessionData`；`evaluateState` 与投影 checkpoint 六方法删除

官方指南 `v0.2.3-alpha.4/session-state-map/`。

| 旧 | 新 | 锚 |
|---|---|---|
| `data.evaluateState(definition)` | `await ctx.sessionData.register(definition)`（返回 effect disposer，可 await 得 `SessionStateHandle`） | `packages/core/session-data/src/data.ts:412` |
| `sessionProjections.checkpoint(session)` | `session.readonlyView().getStates()`（逐键编码 `{ ver: meta.stateVersion, seq: meta.seq, val }`） | — |
| `cache.cachedSnapshot(header, keys, opts)` | `sessionProjections.getProjectionsFromCache(header, keys, opts)` | — |
| `cache.hydratePrepared(data, events)` / `registry.hydrate(...)` | `sessionProjections.getProjections(subject, keys?)` | `packages/session/session-projection/src/index.ts:561` |
| `cache.coldSnapshot(header, cut, events)` | `ctx.sessionData.open(id, { mode: 'read' })` + `getProjections(data)` | — |
| `snapshot` / `snapshotData` | **deprecated**，转发到 `getProjections` | `:586` / `:597` |

- `SessionProjectionRegistry` 现在 **inject `sessionData`，无提供者不激活**；`register(definition)` 在同一 effect 内把 state 注册到 `ctx.sessionData`（`:451`）。
- 删除的方法/类型：`checkpoint`、`restore`、`restoreFloor`、`viewCheckpoint`、`hydrate`、`cachedSnapshot`、`ProjectionCheckpoint`、`ProjectionCheckpointRow`、`evaluateState`。
- `SessionProjectionCache` 改为 inject `['storageDomain','sessionData','sessions']`，写行来源 `getStates()`，读门面移除；`PersistedSessionDataService` 声明 `dsh-session-projection-cache` 为 peer。
- **新错误码**：`SESSION_STATE_UNREGISTERED`（`packages/core/session-data/src/data.ts:271`）——Store 卸载后新建的 Session 上 `toolHistory()` 抛它，`requestHeader()`/`requestContext()` 返回 `undefined`。另有 `SESSION_STATE_INVALID_PERSISTED_FORM`、`SESSION_STATE_VERSION_CONFLICT`（`register` 同步抛）。
- 已释放的键**仍可读**：冻结在最后 `seq`、`meta.registered === false`，直到重新注册（重新注册从 `init` 起新代）。

### 4. 🟡 投影读取语义：停摆单元不再抛、`meta`/`error` 进快照、发布改按事件一帧

官方指南 `v0.2.3-alpha.4/{session-projection-stopped-units,session-projection-publication}/`。

- **`apply` 抛错不再逃逸**：该单元在 Session 上「停在它接受过的前缀」，state 与 watermark 不动，后续事件不再到达它，**其它单元继续驱动与发布**；drive 只 warn 一次（`state "<key>" stopped at seq <n>`，旧文案是 `projection "<key>"`）。
- **`ProjectionSnapshot` 新增两字段**：`meta: Record<key, ProjectionStateMeta>`（`seq` / `stateVersion` / `registered` / `error`，未给选择时含 host-only 键）与 `error?: unknown`（`values` 中第一个停摆键抛出的值）。**要旧行为（任一单元失败即抛）**：`if ('error' in snapshot) throw snapshot.error`。
- **`handle.stateOf(session)` / `readerFor(session)()` / deprecated `stateOf(session, key)` 仍抛**。
- `getProjectionsFromCache` 服务的是**存储行**（无停摆信息）：`meta[key].error` 恒 `false`，停摆单元按行里存的前缀服务。
- **发布语义三改**：①「先读后驱动」不再抑制该事件的帧；②`onChanged`/`onEventChanged` 的 `seq` 是**值反映到的 watermark**，`session.append([...])` **一批只发一次**（带最后成员的 seq 与整批终值）；③未比较过的 client-visible 单元在下一个驱动事件**发一次当前视图**（首次观测值）。
- 只影响帧计数与 `seq` 语义；snapshot/checkpoint/stop/缓存读取不变。

### 5. 🟡 `cachedPredecessorTitle` 删除 → `getProjectionsFromCache`

官方指南 `v0.2.3-alpha.4/projection-cache-cached-snapshot-options/`。

- `ctx.sessionProjectionCache.cachedPredecessorTitle(header)` **删除**。
- 替代：`ctx.sessionProjections.getProjectionsFromCache(header, keys?, { acceptLowerFormatVersion })`——`false`（默认）只接受与 header 同格式版本的记录；`true` 额外接受**更低**格式版本（更高版本**永不**服务）。
- 典型写法：先读当前格式，再降级读低格式（Session 列表与 `list_session` 只读 `title`）。
- `forge-panel` 的变更请求流**不再要求** cache：没有 cache 时未加载 Session 的绑定保持 unknown。

### 6. 🟡 `ArraySessionData` 构造需第二参数 `service`；服务过期即拒

官方指南 `v0.2.3-alpha.4/session-data-service-binding/`。

- `new ArraySessionData(log, service)` / `new ReadonlyArraySessionData(log, service)`（`packages/core/session-data/src/data-array.ts:40`）；`ReadonlyPersistedSessionData(log, service, options?)`，**不再有 protected `ctx` 字段**（改 `service` getter）。
- `SessionDataService` 实例**随插件卸载或 `fiber.restart()` 过期**：过期后 `create` 与提供者 `open` 在**任何存储访问之前** `assertLive(id)` 并抛 `SESSION_DATA_SERVICE_UNAVAILABLE`；`fork` 走绑定服务的 `create`，服务重载后**旧 Session 的 data 不可 fork**（不落盘）。
- 替换服务**不接管**已有 data，任何服务都不把 data 交给另一个。
- 测试侧：`MemorySessionDataService` 把 data 绑到自身，mock 其 `create` 时调原方法要用**已挂载的实例**。

### 7. 🔴 `ctx.sessionActivities` → `ctx.sessionPanelActivities`（客户端活动面改名 + 类型删除）

官方指南 `v0.2.3-alpha.4/session-panel-activities-api/`。

| 旧 | 新 |
|---|---|
| `ctx.sessionActivities`（`SessionActivities.registerSource`） | `ctx.sessionPanelActivities`（`SessionPanelActivities.register`） |
| `SessionActivitySource` | `SessionPanelActivity` |
| `SessionActivityStatus` | `SessionPanelActivityItemStatus`（7 值：`running`/`attention`/`waiting`/`done`/`failed`/`canceled`/`inactive`） |
| 旧 `{ id, status }` 条目形状 | `SessionPanelActivityItem` |

- `@deepseek-ai/dsh-client-ui-session-panel/client` **删除内部组件 prop/快照类型再导出**：`SessionPanelProps`、`SessionPanelInjected`、`SessionPanelToggleProps`、`SessionPanelToggleInjected`、`SessionIsland`、`SessionIslandPart`、`SessionPanelDockable`、`SessionPanelVisibility`、`SessionPanelProbes`、`SessionPanelSectionEntry`、`ProjectRowProps`、`ProjectRowInjected`、`EnvironmentSectionProps`。替代导出：`SessionPanelSectionOwnerProps`、`PanelFoldProps`、`PanelDetailsProps`、`SessionPanelActivityItem*OwnerProps`。
- `@deepseek-ai/dsh-client-ui-jobs/client` 删 `JobsSectionProps`/`JobsSectionInjected`；`@deepseek-ai/dsh-client-ui-agent-team/client` 删 `TeamBoardProps`/`TeamProgressProps`（两者改走 `sessionPanelActivities` 渲染）。
- `sessionPanelActivities` 定义在 `packages/client/ui-session-panel/src/client/activities.ts`（`:350` 重复 id 抛错）。

### 8. 🟡 槽目录 +5（全加性）

`packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` 本车 **144 → 149**：

| 槽 | kind | scope | 用途 | 锚 |
|---|---|---|---|---|
| `conversation.chat.selection-actions` | list | session | 浮动选择胶囊里「Quote text」之后的次级动作 | `:813`（源 `ui-chat/src/client/contract/slots.ts:509`） |
| `conversation.session.panel.activity.item.content` | keyed | session | `expand` 动作条目的展开体（key = activity `id`，仅展开时挂载） | `:2983`（源 `ui-session-panel/src/client/slots.ts`） |
| `conversation.session.panel.activity.item.details` | keyed | session | 条目 hover 卡模板覆盖（title/state/description/usage） | `:3039` |
| `conversation.session.panel.activity.item.status` | keyed | session | 条目状态图标席位 | `:3094` |
| `devtools.bottom.tab` | list | root | Developer tools 底栏页签贡献体 | `:3668` |

- 与 alpha.4 的 `activity.icon` 合成**一整族** activity item 席位；alpha.4 删掉的 `conversation.session.panel.indicator` 仍无替代路径。
- 新增包 `experimental/client-ui-slot-inspector`（槽检视器）与 `devtools.bottom.tab` 同车。

### 9. 🟡 子代理 provider：`prepareContinuable()` → `continuable = true`

官方指南 `v0.2.3-alpha.4/subagent-continuable-provider/`。

- 删除 `SubagentProvider.prepareContinuable()`、`ContinuableCreateRequest`、`ContinuableCreateSpec`；本地 provider 写 `readonly continuable = true`，子代理管理器负责创建子。
- `inheritsParentContext: true` → 管理器把父级**已完成轮次** fork 进每个子；provider **不能再自己返回 `seed`**。
- `childSessionMeta(parent, depth, preset)`——**`isSeeded` 参数删除**；管理器在传继承前缀给 `ctx.agents.create()` 时自行标 `meta.isSeeded: true`。

### 10. 🟡 `Current working directory` 行迁到新插件

官方指南 `v0.2.3-alpha.4/working-directory-context-plugin/`。

- `@deepseek-ai/dsh-working-directory` **不再**注册 `Current working directory: "<path>".` 运行时上下文行、也**不再**每次 prompt 组装前校验目录（其 `inject` 去掉 `systemPrompt`）；现在只记录目录、折进投影、目录变化时排队通知。
- 新插件 **`@deepseek-ai/dsh-working-directory-context`**（`packages/context/working-directory-context/`）承接该行与校验；`dsh-base` / `dsh-sdk-minimal` bundle 已挂。
- **自建组合（未用上述 bundle）受影响**：请求里没有 CWD 行，且目录消失只在下一次 `ensure` 时被纠正。

### 11. 🟡 外部依赖与协议换代

| 项 | alpha.4 | 0.3.0-alpha.1 |
|---|---|---|
| pi-ai | `1.8.0` | **`1.9.0`**（`pnpm-workspace.yaml:84`，patch 同步改名） |
| 模型目录 | — | 删 **22** 个 chat model id、增 **55** 个（`qwen-token-plan*` 各 3 个、`openrouter` 12 个、`opencode-go` 2 个、`opencode` 1 个、`together` 1 个；8 个 openrouter 模型 contextWindow/maxTokens 下调；13 个 huggingface 推理档变化） |
| PTC bootstrap 协议 | `PROGRAM_PROTOCOL_VERSION = 5` | **`6`**（新增可选 `ProgramBootData.disableNodeApi?: boolean`；协议 ≤5 的 bootstrap 报 `bootstrap protocol mismatch; upgrade launch.bootstrapPath with the host`） |
| app-cast `frameRate` 默认 | 30 | **15**（`macOS` 设最小帧间隔 / Win11 24H2+ 由捕获会话节流 / 更早 Windows 在 helper 循环丢帧） |
| macOS CUA `recentActivityWindowMs` 默认 | 60000（lookback） | **30000**（watch 语义；`"off"` 关窗监视，正数为每次使用的监视时长） |
| Windows CUA | — | 新增 `USER_ACTIVE` / `DESKTOP_QUEUE_TIMEOUT` / `INPUT_GAP_TIMEOUT` 三码（三者都表示「动作没有桌面效果」；`inputGap.show` 默认 `off`） |

- **pi-ai 目录变更对插件的影响**：被删 id 的存量 `modelOverrides` 报 missing-catalog 诊断且新值被拒；显式 `models` 条目**丢失目录默认值**；`google-ai-ultra` 列出但 DSH 不提供该 provider。
- **PTC 协议 6**：自定义 `launch.bootstrapPath`、单独安装的 SSH helper（`dsh-ssh`）**不随宿主更新**，必须换同版产物。

### 12. 🟡 Forge 类型面加宽

| 项 | 变化 |
|---|---|
| `ForgeFailure['code']` / `ForgeReadiness['state']` | 新增 `'tool-missing'`（`gh`/`glab` 未找到；以前报 `unavailable` 且消息重复整条命令行）→ **穷尽 switch / `Record<…>` 直接编译失败** |
| `ForgeViewerQuery` | 新增**必填** `state`（`'open'\|'merged'\|'closed'`）、`order`（新 `ForgeViewerOrder`：`'updated'\|'newest'\|'oldest'`）、`author`（登录名或 `null`） |
| `ChangeRequestSummary` | 新增**必填** `state`、`createdAt`（ISO 8601） |
| `forgePanel.reviewLists` | 参数由 `repository` 改为 `ForgeReviewQuery = { repository, states, order, author }` |

### 13. ⚪ 其余变更

- **DeepSeek chat 导入 bundle 退役**：`@deepseek-ai/dsh-deepseek-chat-import` 不再导出 `./cordis.patch.yml`；`@deepseek-ai/dsh-web-app` 在每个 Web/Desktop profile 里挂同 id 行 → 入口改到 **Settings → General → Data management**，New session 旁的按钮消失；**加载 profile 时自动从 `dsh.profile.bundles` 摘除并重写 `package.json`**。导入改为**落盘暂存**（默认上限 512 MiB → **5 GiB**），行新增 `stagingDirectory`（`dsh-web-app` 设 `$DSH_HOME/cache/deepseek-chat-import`）；类型面 `DeepseekChatImportRequest.archive`（字节）→ **`archiveFd`（文件描述符）**，`UploadRouteHandler.import` 收该描述符。⚠ 在行上写 `config` 会替换整段 config → 需重述 `stagingDirectory`。
- **SSH 执行宿主的 ripgrep 下载设置下沉 `bootstrap`**：`npmRegistry` → `bootstrap.ripgrep.sources`（纯 registry 基址列表，不能带凭据/查询/片段）、`downloadTimeoutMs` → `bootstrap.ripgrep.downloadTimeoutMs`、`ripgrepInstallTimeoutMs` → `bootstrap.ripgrep.setupTimeoutMs`、`downloadStallTimeoutMs` → `bootstrap.downloadStallTimeoutMs`；**旧字段在加载期报未知键**。
- **SSH 执行宿主默认供给托管 Node**：配置无 `node` 时不再走远端 `PATH`；要旧行为写 `node: node`（发现主机则 `ssh.node: node`）。
- **无记录 preset 的 Session 在首次 Web 轮次写 `agent-preset/selected`**；此前 `dsh --profile headless --session-id <id>` 能继续收养这类 Session，现在**拒绝**（`session "<id>" runs under agent preset "<preset>", which the one-shot runner does not compose`）；只想看别发消息（打开不写）。
- **`SessionOrigin` 加 `'rewind'`**：`packages/core/session/src/types.ts` 的 `export type SessionOrigin = 'subagent' | 'side' | 'rewind'`——`SessionHeader.origin` 由 2 变体变 **3 变体**（header SHA 换值的主因）；`rewind` 子会话在列表与使用上等同普通 Session。
- **`user/message` 归属新增 `latest-reminder`**（新包 `packages/context/latest-reminder`）：`UserMessage.source` 的 attribution-only 取值集从 5 项变 6 项（`action-cards`/`im`/`latest-reminder`/`tmux-context`/`user-question-reply`/`working-directory`）——按 `source` 穷尽匹配的代码要补。
- **`devtools.bottom.tab` 与 `experimental/client-ui-slot-inspector`**：开发者工具底栏 + 槽检视器进门。
- **新包 18 个**（`packages/**/package.json` 435 → 445，+18/−8）：`account/deepseek-chat-import`、`bundle/sdk-preset`、`client/ui-device-info`、`context/latest-reminder`、`context/working-directory-context`、`experimental/{app-cast,client-ui-exec-host,client-ui-rewind,client-ui-slot-inspector,cua-animations,exec-host,exec-host-local,exec-host-ssh,exec-host-ssh-config,tool-exec-host}`、`fs/fs-exec-host`、`host/device-hub`、`telemetry/host-environment`。
- **删除/迁址 8 个**：`experimental/{client-ui-environment,deepseek-chat-import,environment,environment-local,environment-ssh,environment-ssh-config,tool-environment}`、`fs/fs-env`（前七个是 §1 改名，后一个是 §13 退役迁 `account/`）。

### 13.1 本车 22 篇指南（全挂 `docs/upgrade-guide/v0.2.3-alpha.4/` 目录）

`git ls-tree -d --name-only dsh-v0.3.0-alpha.1 docs/upgrade-guide/v0.2.3-alpha.4/` = **22** 个主题（`guide.md` 计 22 篇；总数 255 → 277）。**目录名是 alpha.4，落地在 0.3.0-alpha.1**——照目录名写 peer 上界会误挡 alpha.4（同 alpha.1/2/3 的「目录名 = 变更所属版本，≠ 落地版本」纪律，本线第四例）。

| 族 | 主题 |
|---|---|
| 执行宿主改名（本车最广） | `exec-host-rename`、`exec-host-ssh-bootstrap-settings`、`exec-host-ssh-node-runtime` |
| Session 状态/投影（本车最深） | `session-state-map`、`session-projection-publication`、`session-projection-stopped-units`、`projection-cache-cached-snapshot-options`、`session-data-service-binding`、`session-panel-activities-api` |
| Agent / 子代理 | `agent-creation-registry`、`declarative-agent-config`、`subagent-continuable-provider`、`unrecorded-session-preset` |
| 组合/包 | `working-directory-context-plugin`、`deepseek-chat-import-bundle-retired` |
| 依赖/协议 | `pi-ai-1-9-model-catalog`、`ptc-bootstrap-protocol` |
| Forge | `forge-tool-missing-failure`、`forge-viewer-list-queries` |
| CUA / 桌面 | `cua-macos-window-watches`、`cua-windows-user-active`、`app-cast-frame-rate` |

---

## 对插件作者的即时含义

1. **必做（碰执行环境/远程宿主的）**：按 §1 全族改名——组合行 `environment*` → `exec-host*`、`ctx.environments` → `ctx.execHosts`、`ToolDefinition.environment` → `host`、`ENVIRONMENT_*` 错误码 → `EXEC_HOST_*`/`HOST_*`；profile `dsh.profile.bundles` 里的 `dsh-client-ui-environment` 也要改（否则装载失败）。
2. **必做（`agent-loop` 配置里写过 `agents:` 的）**：删掉该键（含空数组），否则**配置校验失败**；要程序化建 Agent 改 `ctx.agents.create/resume/createFromData`。
3. **必做（注册/读取 Session state 的）**：`evaluateState` → `await ctx.sessionData.register(...)`；checkpoint 六方法与 `ProjectionCheckpoint*` 类型删除，改用 `readonlyView().getStates()` / `getProjectionsFromCache` / `getProjections`；组合须先挂 `sessionData` 提供者，否则 registry 不激活。
4. **必做（依赖「投影 apply 抛错会冒泡」的）**：改读 `snapshot.error` / `meta[key].error`；要旧行为显式 `if ('error' in snapshot) throw snapshot.error`。
5. **必做（client 侧注册活动条目的）**：`ctx.sessionActivities.registerSource` → `ctx.sessionPanelActivities.register`，类型改 `SessionPanelActivity*`；从三个 client 入口 import 内部 prop 类型的编译即断。
6. **必做（本地子代理 provider）**：`prepareContinuable()` → `readonly continuable = true`；`childSessionMeta` 去掉 `isSeeded` 实参。
7. **应做（自建组合不用 `dsh-base`/`dsh-sdk-minimal` 的）**：补挂 `@deepseek-ai/dsh-working-directory-context`，否则请求里没有 CWD 行。
8. **应做（按模型 id / Forge 类型 / PTC bootstrap 分支的）**：核对 pi-ai 1.9 目录（22 删 / 55 增）；Forge 两处联合类型加 `'tool-missing'`、`ForgeViewerQuery` 补三必填；自定义 `launch.bootstrapPath` 换协议 6 产物。
9. **装载判据**：枚举式 `engines.dsh` 清单需追加 `0.3.0-alpha.1` 一行（本车换 runtime 字符串；闸门 blob 未换挡，caret 主张仍不成立）。
10. **零动作者**：只用 `ctx.agents.*` 建 Agent、只走公开 `ctx.*` 缝与公开 slot、不注册 Session state、不碰执行宿主、不做 offset 级日志解析的插件。

---

## 锚点刷新

| 面 | alpha.4 | 0.3.0-alpha.1 | 判据 |
|---|---|---|---|
| `data-plugin-config` 行号（`packages/client/ui-plugin-manager/src/client/PluginManagerPage.tsx`） | 708 / 758 / 894 / 900 | **708 / 758 / 894 / 900**（未漂） | `git grep -n 'data-plugin-config' <tag> -- packages` |
| `session-format`（`packages/core/session/src/types.ts`） | `07afd79c6f1b` | `39237f1b4d80` | **值仍 4**；`SessionOrigin` 由 2 变体变 3 变体（`+rewind`）——blob 变且**事实变** |
| `persistence-catalog`（`docs/persistence-catalog.md`） | `5e8fff0d65ed` | `f86a932f8c82` | **7 个 SHA 换值**（见「关键事实」），event 名集合未变 |
| `skill seam`（`packages/skill/skill/src/index.ts`） | `25218a8484df` | `963215039749` | `ctx.skills` 注册面事实未变，blob 漂移 |
| `settings`（`packages/settings/settings/src/index.ts`） | `1fbcacce58de` | `0e6d232335c9` | 事实未变，blob 漂移 |
| `cordis-root`（`vendor/cordis/src/context.ts`） | `5cbb27d6c6ed` | `5cbb27d6c6ed` | **零 diff** |
| `slot-catalog.ts` | 144 key | **149 key**（+5/−0，见 §8） | `grep -cE "key: '"` |
| 能力缝表 | 136 缝名 | **139 缝名**（+6/−3，见「关键事实」） | `grep -oE '`ctx\.[A-Za-z0-9_]+`' \| sort -u \| wc -l` |
| 包清单 `packages/**/package.json` | 435 | 445 | +18/−8（含改名） |

---

## 未核实项

1. **本车未装机冒烟**：`ctx.sessionData` 承载 State Map 后的**运行态**（`register` 的 await 时机、`SESSION_STATE_UNREGISTERED` 的实际触发边界、`fiber.restart()` 后 data 失效形态）仅源码 + 指南级 VERIFIED。
2. **pi-ai 目录数字（22 删 / 55 增）为目录级比对口径**，本库未在本地装 1.8.0/1.9.0 两版重跑（模型 id 集来自 installed pi-ai 包，不在 git 树内）。
3. **CUA 三码与 app-cast 帧率**为官方指南口径，未在 Windows/macOS 实机复现。
4. **14 键探针串**：沿续 alpha.1/2/3/4 口径未校准，本车未复跑（记 PENDING）；装载判据以闸门 blob 直测为准。

---

## 复核命令

```bash
# 车体与规模
git -C $repo rev-parse dsh-v0.3.0-alpha.1                                         # 741a7ae1a55f；2026-12-11 20:59:15 +0800
git -C $repo rev-list --count dsh-v0.2.3-alpha.4..dsh-v0.3.0-alpha.1              # 744
git -C $repo --no-pager diff --shortstat dsh-v0.2.3-alpha.4 dsh-v0.3.0-alpha.1    # 3763 / +156644 / -34699

# 闸门零换挡（第 12 个连续同 blob tag）
git -C $repo rev-parse dsh-v0.2.3-alpha.4:packages/boot/app-boot/src/plugin-compatibility.ts \
                       dsh-v0.3.0-alpha.1:packages/boot/app-boot/src/plugin-compatibility.ts   # 均 2e4ca5736a77

# 格式与 Node 地板
git -C $repo grep -h 'SESSION_FORMAT_VERSION =' dsh-v0.3.0-alpha.1 -- packages | head -3       # 4 / SQLITE_... = 4
git -C $repo show dsh-v0.3.0-alpha.1:package.json | grep -A2 '"engines"'                       # ^24.22.3 || >=26.13.1

# 缝 / 槽 / 包 / 指南
diff <(git -C $repo show dsh-v0.2.3-alpha.4:docs/capability-seams.md | grep -oE '`ctx\.[A-Za-z0-9_]+`' | tr -d '`' | sort -u) \
     <(git -C $repo show dsh-v0.3.0-alpha.1:docs/capability-seams.md | grep -oE '`ctx\.[A-Za-z0-9_]+`' | tr -d '`' | sort -u)   # +6/−3
diff <(git -C $repo show dsh-v0.2.3-alpha.4:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -oE "key: '[^']+'" | sort) \
     <(git -C $repo show dsh-v0.3.0-alpha.1:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -oE "key: '[^']+'" | sort)  # +5
diff <(git -C $repo ls-tree -r --name-only dsh-v0.2.3-alpha.4 -- packages | grep -E '^packages/[^/]+/[^/]+/package\.json$' | sort) \
     <(git -C $repo ls-tree -r --name-only dsh-v0.3.0-alpha.1 -- packages | grep -E '^packages/[^/]+/[^/]+/package\.json$' | sort) | grep -c '^>'   # 18
git -C $repo ls-tree -r --name-only dsh-v0.3.0-alpha.1 -- docs/upgrade-guide | grep -c '/guide\.md$'   # 277（a.4 为 255）
git -C $repo ls-tree -d --name-only dsh-v0.3.0-alpha.1 docs/upgrade-guide/v0.2.3-alpha.4/ | wc -l       # 22

# §1 exec-host 改名
git -C $repo show dsh-v0.3.0-alpha.1:packages/experimental/exec-host/package.json | grep '"name"'        # @deepseek-ai/dsh-exec-host
git -C $repo grep -n "super(ctx, 'execHosts')" dsh-v0.3.0-alpha.1 -- packages/experimental/exec-host/src
git -C $repo grep -n "super(ctx, 'toolExecHosts')" dsh-v0.3.0-alpha.1 -- packages/experimental/tool-exec-host/src
git -C $repo grep -n 'HostUnsupportedError\|HostUnavailableError' dsh-v0.3.0-alpha.1 -- packages/core/tools/src/contracts.ts
git -C $repo grep -n 'setHosts(' dsh-v0.3.0-alpha.1 -- packages/core/tools/src/index.ts                  # :512
git -C $repo grep -rn 'ENVIRONMENT_UNSUPPORTED' dsh-v0.3.0-alpha.1 -- packages | head                    # 空
git -C $repo diff --numstat dsh-v0.2.3-alpha.4 dsh-v0.3.0-alpha.1 -- docs/tool-catalog.md               # 21 8（+29/−8）
git -C $repo show dsh-v0.3.0-alpha.1:docs/tool-catalog.md | grep -nE '^\| `@deepseek-ai/dsh-tool-exec-host`'  # change_host, list_host
git -C $repo show dsh-v0.3.0-alpha.1:docs/tool-catalog.md | grep -n 'list_host'                          # 表行 + 章节标题 + Schema + 说明四处

# §2 agent 创建
git -C $repo grep -n 'createAgent(' dsh-v0.3.0-alpha.1 -- packages/core/agent-loop/src/index.ts          # :192 工厂 / :472 private
git -C $repo grep -n "super(ctx, 'agents')" dsh-v0.3.0-alpha.1 -- packages/core/agent/src/index.ts       # :304
git -C $repo grep -rn 'CONFIGURED_AGENT_IDENTITIES_KEY' dsh-v0.3.0-alpha.1 -- packages | head            # 空

# §3 Session state map
git -C $repo grep -n 'register<K extends string' dsh-v0.3.0-alpha.1 -- packages/core/session-data/src/data.ts   # :412
git -C $repo grep -rn 'evaluateState' dsh-v0.3.0-alpha.1 -- packages | head                              # 空
git -C $repo grep -rn 'restoreFloor\|viewCheckpoint\|cachedSnapshot' dsh-v0.3.0-alpha.1 -- packages/session/session-projection/src | head  # 空
git -C $repo grep -rn 'SESSION_STATE_UNREGISTERED' dsh-v0.3.0-alpha.1 -- packages | head                 # data.ts:271

# §6/§7
git -C $repo grep -n 'constructor(log' dsh-v0.3.0-alpha.1 -- packages/core/session-data/src/data-array.ts      # :40 (log, service)
git -C $repo grep -rn 'sessionActivities' dsh-v0.3.0-alpha.1 -- packages | head                          # 空
git -C $repo grep -n 'sessionPanelActivities' dsh-v0.3.0-alpha.1 -- packages/client/ui-session-panel/src/client/index.ts  # :53

# §11 依赖与协议
git -C $repo grep -n 'pi-ai@' dsh-v0.3.0-alpha.1 -- pnpm-workspace.yaml                                 # 1.9.0
git -C $repo grep -n 'PROGRAM_PROTOCOL_VERSION' dsh-v0.3.0-alpha.1 -- packages/ptc-runtime/ptc-runtime-node/src/protocol.ts  # 6

# 持久化 SHA
git -C $repo grep -n 'SessionOrigin =' dsh-v0.3.0-alpha.1 -- packages/core/session/src/types.ts          # 'subagent' | 'side' | 'rewind'
git -C $repo show dsh-v0.3.0-alpha.1:docs/persistence-catalog.md | grep -A20 '^#### `workspace-root/change`'   # 新增 host?: { id, cwd }

# npm 态
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json   # alpha=0.3.0-alpha.1；latest=next=0.2.2-rc.5
```

---

## 时间线定位

- 0.2.3 线：[`alpha.1`](../v0.2.3-alpha.1/README.md)（跨线重组车，声明 Node 地板）→ [`alpha.2`](../v0.2.3-alpha.2/README.md)（运行时统一车，近空 bump）→ [`alpha.3`](../v0.2.3-alpha.3/README.md)（客户端运行时换代：React 19 + 包根→`/client`）→ [`alpha.4`](../v0.2.3-alpha.4/README.md)（Session 数据层拆包 + Cordis 派发语义）→ **`0.3.0-alpha.1`（本车：执行宿主改名 + Session 状态层上移）**。
- **线已换号**：`0.2.3-alpha.4` → **`0.3.0-alpha.1`** 不是同线续号而是**跨 minor 开线**。闸门 blob 至此在 **12 个 tag 连续同一**（0.2.2 线七车 alpha.2/alpha.3/rc.1–rc.5 + 0.2.3 线四车 alpha.1–alpha.4 + 0.3.0 线首车）——但 `engines.dsh` 是**枚举/范围字符串**，跨 minor 后 `>=0.1.0-rc.8 <0.3.0-0` 的**上界已不再覆盖**本车（`0.3.0-alpha.1` 落在 `<0.3.0-0` 之外），这是本车 peer 面最容易被漏掉的一条。
- **断代节奏**：0.2.3 线是「alpha.3 换客户端运行时、alpha.4 换会话数据层」，0.3.0 线首车是「**换命名空间**」——`environment`→`exec-host`、`sessionProjections` 的 state 面→`sessionData`、`agentLoop` 的创建面→`agents`、`sessionActivities`→`sessionPanelActivities`。四处都是「名字变了、判定逻辑没变」。
- **下一车观察点**：`sessionProjections` 里 `snapshot`/`snapshotData` 两个 deprecated 入口何时删除；`SessionPanelActivityItem*` 席位族是否继续扩张（本车已 +4）；`exec-host*` 是否继续向 `host/*` 域收敛（本车已新增 `host/device-hub`、`telemetry/host-environment`）；`0.3.0` 正式版前 `pi-ai` 是否再换代。
