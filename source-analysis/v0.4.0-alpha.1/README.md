# DSH 0.4.0-alpha.1 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.4.0-alpha.1`（`e018ed8b99eca2bef24dcd5299146e4e9ab002c4`，2026-12-23 21:11:00 +08，PR #11071 `worktree-release-vendor-0.4.0-alpha.1`，release 提交标题 `release(vendor): prepare cordis 4.2.2-alpha.3 family for DSH 0.4.0-alpha.1`）
> **npm 状态（2026-12-24 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.4**、`next` = **0.3.0-rc.5**、`alpha` = **0.4.0-alpha.1**——**`alpha` 通道本车起由 0.3.0-alpha.1 换线到 0.4.0 线**；stable/next 仍是 0.3.0 预发布
> **性质**: **跨 minor 开线车（0.3.0-rc.5 → 0.4.0-alpha.1），本项目迄今单车间隙最大的一车**——不是一个主题，是 **0.3.0-rc.2 ～ 0.4.0-alpha.1 四个版本目录的积压改动一次性落地**：Cordis `4.2.2-alpha.3` 家族（18 包）带三项行为变更（关联服务键 `.`→`:`、`ctx.on/once` 选项对象、`agentCarrier`/`parentAgentOptionsForDelegation` 删除）；执行主机策略 `tool-exec-host` → `exec-host-policy` 改名并改会话级允许主机列表；`workflow` / `ralph` 工具族整族移除；Workspace 存储域 v3（拥有 environment 而非单一 directory）；新 core 缝 `ctx.auxiliaryModel` + 新包 `@deepseek-ai/dsh-auxiliary-model`；**36 篇官方升级指南整批新增、1 篇删除**；能力缝 140→**141**（+3/−2）、槽 152→**160**（+9/−1）、持久化事件 65→**66**（+`environment/change`，5 个既有 event SHA 换值）。**装载闸门 blob 未变（第 18 个连续），但跨 minor 后 `<0.4.0-0` 上界同样不再覆盖 0.4.0 线——必须抬到 `<0.5.0-0`。**
> **统计**: 5486 files / +159633 / −100495（`git diff --shortstat rc.5 alpha.1`）；其中 **474 个 `package.json`**（435 个包名改版本串 `0.3.0-rc.5`→`0.4.0-alpha.1`，另有新增/删除包的清单文件）；`vendor/` 80 files / +4612 / −666；`vendor/cordis/src/` 6 files / +58 / −36。**文件数里含大量测试、fixture、`.agents/notes` 与 locale 生成物——不要用文件数判车大小。**

---

## 关键事实

| 面 | rc.5 → 0.4.0-alpha.1 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`，第 **18** 个连续同 blob tag）——**但这是跨 minor 车：`<0.4.0-0` 对 `0.4.0-alpha.1` 同样拒载**（semver 里 `0.4.0-alpha.1` > `0.4.0-0`），支持 0.4.0 线的区间必须写 **`<0.5.0-0`** |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts` 值不变；行号 `:92` → `:93`） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1` |
| 根 `package.json` `version` | `0.3.0-rc.5` → **`0.4.0-alpha.1`** |
| `docs/capability-seams.md` | **缝 140 → 141**（表行 `^\| .ctx` 计数；文件 +42/−35）——**+3 新增 / −2 删除**：+`ctx.auxiliaryModel`（`core`，owner `auxiliary-model`）、+`ctx.execHostPolicy`（`service`，owner `exec-host-policy`，**`ctx.toolExecHosts` 的改名**）、+`ctx.worktreeUi`（`service`，owner `client-ui-worktree`）；−`ctx.toolExecHosts`（改名）、−`ctx.workflowEngine`（随 workflow/ralph 移除）。另有 `ctx.execHostOption`、`ctx.worktrees`、`ctx.ptcRuntime`、`ctx.compaction`、`ctx.subagents` 等行的 owner/消费方/描述改写 |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **槽 152 → 160**（`^\s+key: '` 计数；文件 +574/−157，目录表结构同步扩展）——**+9 / −1**：+`conversation.hero.headline`（hoc/root）、+`conversation.hero.workspace.mark`（list/session）、+`conversation.input.model.teamIcon`（single/session）、+`plugins.bundle.settings`（list/root）、+`plugins.item.preview`（keyed/root）、+`plugins.section.detail`（keyed/root）、+`sidebar.right.tab.document.office.pdf.action`（keyed/session）、+`sidebar.workspaces.header.action`（list/root）、+`workspace.dialogs.directoryFlow`（single/root）；**−`connectors.actions`**（list/root，Connectors 页签标题行尾动作位） |
| `docs/persistence-catalog.md` | **event 65 → 66**：+**`environment/change`**（SHA `720aefd2…`）；**5 个既有 event 的 SHA 换值**：`assistant/attempt`、`assistant/message`、`compaction/summary`、`llm/retry`、`turn/end`；删除 Workflow 相关 payload 类型表（`WorkflowAgentOutcome` / `WorkflowStopReason` 等）；`llm/retry` 的失败原因加 `traceId?: string`、`max-tokens` 变体带 `maxTokens?`。256 行以上变化（文件 +305/−219） |
| `packages/client/ui-primitives/src/client/index.ts` | **导出 +4 / −0（纯加性）**：`FailureNotice`、`useRetryNotice`（来自 `./FailureNotice.tsx`）；`useRetryMenu`、`type MenuRetry`（来自 `./useRetryMenu.tsx`）。既有导出零删除 |
| `packages/llm/llm/src/error.ts` | **零 diff**（blob 与行数 236 不变；错误码集合不变） |
| `packages/settings/settings/src/index.ts` | **零 diff**（blob `0e6d232335c9e53c5122f09022253fd87c560549` 不变） |
| locale / `ctx.root` | `locale` 面零事实变化；`vendor/cordis/src/context.ts` blob 变（4 行改动）但 `ctx.root` 形态**仍是 property**（sync 报 blob-only）；`vendor/cordis/src/` 6 个源文件改动是下方三项 Cordis 行为变更 |
| 插件详情页 DOM 锚 `data-plugin-config` | **漂移 −133/−132/−36/−37**：`711 / 761 / 897 / 903` → **`578 / 629 / 861 / 866`**。`PluginManagerPage.tsx` **1816 行规模改动**、`.module.css` **599 行改动**（新增 CSS Module 类名 `unified.section` / `css.detailSections`）；`.detailSections` 仍在、仍 `display:flex; flex-direction:column; gap:32px; margin-top:32px`（CSS 行号 `1604` → **`1739`**）——`section[data-plugin-config]` + `order` 手法**仍成立，但前两处改用 `unified.section`、后两处 `css.detailSection`，选择器要以 `data-plugin-config` 为准** |
| 包结构（`packages/**/package.json` 全量口径） | **452 → 450（净 −2）**：**+6 新增 / −8 删除**（无改名迁移）。新增：`@deepseek-ai/dsh-client-ui-code-viewer`（`client/ui-code-viewer`）、`@deepseek-ai/dsh-progress-updates`（`context/progress-updates`）、`@deepseek-ai/dsh-client-ui-worktree`（`experimental/client-ui-worktree`）、`@deepseek-ai/dsh-exec-host-policy`（`experimental/exec-host-policy`）、`@deepseek-ai/dsh-auxiliary-model`（`llm/auxiliary-model`）、`@deepseek-ai/dsh-session-environment`（`session/session-environment`）。删除：`@deepseek-ai/dsh-tool-exec-host`（**改名为 exec-host-policy**）、`@deepseek-ai/dsh-tool-ralph`、`@deepseek-ai/dsh-experimental-ralph-bundle`、`@deepseek-ai/dsh-tool-workflow`、`@deepseek-ai/dsh-workflow`、`@deepseek-ai/dsh-workflow-ptc`（workflow 族全删）、`@deepseek-ai/dsh-client-ui-workflow-run`、`@deepseek-ai/dsh-agent-tool-presentation`（工具注册选择器退役）。（sync.mjs 的二级目录窄口径为 443→441，只计 `packages/<域>/<包>/package.json`；与全量口径差 9 个 fixture/template 清单，两种口径别混算） |
| `docs/upgrade-guide/` | **283 → 318（+36 新增 / −1 删除）**。新增 36 篇按目录：`v0.3.0-rc.2/` **7**、`v0.3.0-rc.3/` **5**、`v0.3.0-rc.4/` **13**、`v0.4.0-alpha.1/` **11**；删除 `v0.2.3-alpha.4/exec-host-ssh-node-runtime/` 三件套 |
| `docs/tool-catalog.md` | **变**（+20/−156）：工具包行 39 → **37**；`@deepseek-ai/dsh-tool-exec-host` 行 → `@deepseek-ai/dsh-exec-host-policy`（工具名仍 `change_host`/`list_host`，Requires 增 `ctx.fs`）；**`@deepseek-ai/dsh-tool-ralph`（`ralph`）与 `@deepseek-ai/dsh-tool-workflow`（`workflow`）两包整段删除** → 模型可见工具少 `ralph`、`workflow` |
| `vendor/` 版本族 | **18 个 vendor 包全部抬到 `*-alpha.3` 家族**：cordis `4.2.1` → **`4.2.2-alpha.3`**、cosmokit `1.10.2-alpha.3`、schemastery `3.20.2-alpha.3`、loader/include/group/hmr/logger-console `1.2.2-alpha.3`、http `1.6.3-alpha.3`、element `0.3.3-alpha.3`、fetch-file `1.0.6-alpha.3`、timer `1.3.2-alpha.3`、im 六包 `*-alpha.3`。**本车起 vendor 不再是「只改版本串」——cordis src 6 文件 + 多项行为变更、im/loader 也有实质改动** |

---

## 核心变更

> 本车 36 篇官方指南即是官方承认的行为变更清单。以下按「对第三方插件作者的杀伤半径」排序；每篇指南的**目录名是变更所属版本、落地都在本车**（alpha.1 是 0.4.0 线首个 tag，却同时补挂了 rc.2/rc.3/rc.4 三个目录的指南）。

### 1. 🔴 Cordis `4.2.2-alpha.3`：关联服务键 `.` → `:`（现在的静默兼容是临时的）

官方指南 `docs/upgrade-guide/v0.4.0-alpha.1/cordis-associate-colon/guide.md`：

- Cordis 解析**关联子服务**改用 `:`（对应上游 cordiverse/cordis#383），**JS 属性访问 `ctx.<父>.<子>` 仍是点号**。
- 三组内置键改名：`remote.<namespace>` → **`remote:<namespace>`**；`connection.authentication` → **`connection:authentication`**；`uiSession.sessionStatus`（及 `uiSession.<name>`）→ **`uiSession:<name>`**。
- 影响面：在 **`inject`**、`ctx.inject()`、`ctx.get()`、`ctx.set()`、`ctx.provide()`、`ctx.isolate()`、`ctx.intercept()`、Loader `isolate`/`intercept` 配置键里写了这些服务键的插件/测试/`cordis.yml`/patch；以及用 `Service.tracker.associate` 自定义关联服务的插件（子键写 `<associate>:<prop>`）。
- **兼容性是临时的**：本车 vendored cordis + loader 会把 `.` 静默归一成 `:`（patch P19），旧写法**无警告照常跑**——所以「升级后没坏」不等于「不用改」；后续 breaking 版本会删掉这层。第一方源码受 `verify-cordis-service-keys` 约束（服务键只允许 `标识符(:标识符)*`）。
- 迁移样例：`inject = ['remote', 'remote.goals']` → `['remote', 'remote:goals']`；属性读 `ctx.remote.goals` 不动。

### 2. 🔴 Cordis 监听器选项不再接受 boolean；`agentCarrier` 删除

官方指南 `v0.4.0-alpha.1/cordis-event-options/guide.md`、`agent-carrier/guide.md`：

- `ctx.on()` / `ctx.once()` 的第三参数现在是 `EventOptions` 对象，**boolean 不再是 `prepend` 简写**（对应 cordiverse/cordis#460）：`ctx.on(ev, fn, true)` 在运行时**按普通顺序注册**（不再前置）且 tsc 报错；`false` 直接删掉。迁移：`ctx.on('session/event', fn, true)` → `ctx.on('session/event', fn, { prepend: true })`。**这是静默行为倒退**（监听顺序变了但代码还能跑），靠类型检查或测试顺序断言抓。
- `@deepseek-ai/dsh-agent` **不再导出 `agentCarrier`**：用 `agentEvents(ctx, agent)` 的把第三参省掉；直接派发的从 `@deepseek-ai/dsh-scope` 导入 `scopeTarget(agent, agent)`。

### 3. 🔴 `workflow` / `ralph` 工具族整族移除

官方指南 `v0.3.0-rc.3/workflow-ralph-removal/guide.md`；工具目录、包清单、seams 同步证实：

- DSH **不再提供 `workflow` 工具**（JS 编排）与 **`ralph` 工具**（fresh-agent 重复轮）；**引擎 `@deepseek-ai/dsh-workflow`、`@deepseek-ai/dsh-workflow-ptc`、`@deepseek-ai/dsh-tool-workflow`、`@deepseek-ai/dsh-tool-ralph`、`@deepseek-ai/dsh-experimental-ralph-bundle`、`@deepseek-ai/dsh-client-ui-workflow-run` 全部删除**；能力缝 `ctx.workflowEngine` 消失。
- **打开 profile 时宿主自动把退役的 `@deepseek-ai/dsh-experimental-ralph-bundle` 从已选 bundle 列表移除**；既有会话仍可打开并显示当时的工具调用与结果，但**专用 workflow run 卡片没了**。
- 迁移：自定义 `cordis.patch.yml`/bundle patch/preset 插件列表删掉这些行与覆盖、删掉只服务于它们的 `workflowEngine` isolation/inject；`system-prompt` 的 `config.toolOrder` 去掉 `workflow`/`ralph`；自定义插件里 `getSectionOrder('TOOL_WORKFLOW')`/`('TOOL_RALPH')` 换掉；技能与提示词里让模型调 `workflow`/`ralph` 的改成用子代理工具（`subagent` 系列）逐个委派；自研编排改 `ctx.subagents` / 子代理激活（`delivery: 'caller'`）。若你的插件/预设引用了这些行或包，**profile 启动会报缺插件/校验失败**。

### 4. 🔴 执行主机策略改名 `tool-exec-host` → `exec-host-policy`，并把授权改成「会话级允许主机列表」

官方指南 `v0.3.0-rc.3/exec-host-policy-rename/guide.md`、`exec-host-allowed-hosts/guide.md`、`exec-host-workspaces/guide.md`：

| 旧 | 新 |
|---|---|
| 包 `@deepseek-ai/dsh-tool-exec-host` | **`@deepseek-ai/dsh-exec-host-policy`** |
| 插件 id `tool-exec-host` | **`exec-host-policy`** |
| 缝 / 接口 `ctx.toolExecHosts`（`ToolExecHostService`） | **`ctx.execHostPolicy`**（`ExecHostPolicyService`） |
| Session 投影 `toolExecHost` | **`execHostPolicy`** |
| runtime-context 条目 `tool-exec-host:current` | **`exec-host-policy:current`**（旧会话会以新名再收一次） |
| `ToolExecHostSelectionError`（`TOOL_EXEC_HOST_SELECTION_INVALID`） | **`ExecHostSelectionError`**（`EXEC_HOST_SELECTION_INVALID`） |
| `WorktreeSessionError`（`HOST_SWITCH_AFTER_WORKTREE`） | **`WorktreeError`**（`WORKTREE_HOST_UNSUPPORTED`） |

- 服务方法重写：`hosts()` → `ctx.execHosts.list()`；`selectionOf(session)` → `currentHost(session)`（本地返回 `{ kind:'local' }` 而非 `undefined`，远端以 `id` 而非 `host` 命名）；`set(session, selection)` 拆成 `setAllowedHosts(session, hosts)` + `await setCurrentHost(agent, host)`；新增 `allowedHosts(session)`、`canSwitchHosts(session)`；类型 `ToolExecHost`/`ToolExecHostSelection` 删，改 `AllowedHost`。
- **行为反转**：以前「注册了的主机对所有会话可用，仅 `allowHostSwitch` 控制模型能否切」；现在**每个 Session 有一份允许主机列表，默认只有本机**，模型只能点名列表内的机器。越界：`switch` 风格报 **`HOST_NOT_ALLOWED`**（错误码新）；`parameter` 风格把该主机名当非法参数并把省略参数也拒为 `HOST_NOT_ALLOWED`。`allowHostSwitch` 设置与字段**删除**（profile 仍写了也不报错，但无效）。**升级前选了执行主机的旧会话，其调用会 `HOST_NOT_ALLOWED`——在新会话里继续。**
- Execution Host bundle（`packages/experimental/client-ui-exec-host`）：New Session 上方「选主机 + 目录」的选项**移除**，改成「在主机上的文件夹登记为 workspace，workspace 的每个新会话都在那台机器的那个目录跑工具调用」；bundle 的插件行**要求 `workspaces` 设置**；本机 workspace 不能再指定跑到别的机器上。`ctx.execHostOption` 缝改由 `client-ui-exec-host` 自己拥有，描述改为「主机文件夹的 workspaces」。
- `@deepseek-ai/dsh-subagent`：`appendDelegatedPolicyOverrides` 第一参数改为子级 context；`DelegatedPolicyOverrides` 必填 `execHosts`；本地子代理继承父级主机列表，缺失时报 `EXEC_HOSTS_UNAVAILABLE`，cwd 不适用报 `EXEC_HOST_CWD_UNSUPPORTED`。
- `SkillLookupOptions.hostIsOnlyMachine` 默认 `false`：`ctx.skills.list/snapshot/get` 带 `host` 不再只读那个主机（要旧语义传 `true`）。

### 5. 🔴 Workspace / Schedule 存储域升到 v3（数据结构换代）

官方指南 `v0.4.0-alpha.1/workspace-environment/guide.md`、`workspace-identity-by-id/guide.md`、`workspace-client-environments/guide.md`：

- **`workspace` 存储域 → v3**：一个 workspace **拥有一个 environment，其中列出它的 directories**，不再是「命名一个 directory」；**`Workspace.path` 与 `Workspace.status()` 删除**；成员关系不再由会话目录决定；**旧版 DSH 会拒绝读取被重写后的文件**（降级不可逆，升级前备份可回滚）。
- **`schedule` 存储域 → v3**：计划任务与 webhook 的会话请求用 **`workspaceId`** 命名 workspace（不再用目录）；**建会话时给一个目录不会再让它进入某个 workspace**；`workspace.rename` 现在允许改成另一个 workspace 已在用的标题。
- **`workspace/follow` 流、`IWorkspaces`、Workspace UI 的注入面都带上了每个 workspace 的 environment**：流消费方要处理新的 baseline/increment 两段；目录选择器 provider 多一个洞；重命名对话框成员让位给「Edit workspace」对话框。
- 新包 **`@deepseek-ai/dsh-session-environment`**（`packages/session/session-environment`）与持久化新事件 **`environment/change`** 是本组的数据层配套；新缝 `ctx.worktreeUi` / 新包 `@deepseek-ai/dsh-client-ui-worktree` 来自 `v0.3.0-rc.4/forge-worktree-split/guide.md`（worktree 选项、`forgePanel` 的 worktree 相关 Remote 方法、`worktreePrefix` 设置迁到 worktree 服务与 `client-ui-worktree`）。
- 直接写 workspace/schedule 存储文件或读 `Workspace.path`/`status()` 的插件必改；只走官方 UI 的零动作。

### 6. 🔴 Agent 面：工厂合并为 `start()`；`agent/request-error` → `agent/request-finish`；测试注册面迁移

- 官方指南 `v0.3.0-rc.4/agent-factory-start/guide.md`：发布包 `@deepseek-ai/dsh-agent` 把工厂方法 `createAgent` / `createFromData` / `resume` 合并为 **`AgentFactory.start(ownerCtx, request)`**；注册表仍暴露三个方法并返回调用方持有的 **`AgentHandle`**；`ctx.agents.register(agent)` **不再存在**（测试/基准/脚本/外部插件改从 `@deepseek-ai/dsh-agent-loop-testkit` 用 **`registerTestAgent`**，见 `v0.3.0-rc.2/agent-testing-register/guide.md`）；给 `create` 传非空 `seed`/正 `inheritedEventCount`/`parentSource`/`meta.isSeeded: true` 会得到 `HarnessError` **`AGENT_INVALID_OPTIONS`**；向 `createFromData` 传 `mode: 'restore'` 报错（恢复已持久化会话用 `resume`）。
- 官方指南 `v0.3.0-rc.4/agent-request-finish-event/guide.md`： agent loop 在**每次模型请求尝试之后**（不论结束原因）统一派发一个 waterfall **`agent/request-finish`**，**删除 `agent/request-error`**（只在失败时触发）与 `@deepseek-ai/dsh-agent-loop` 的 **`RequestErrorAction`** 类型。载荷：`failure` → **`reason: FinishReason`**（失败尝试 `reason.kind` 为 `error`｜`aborted` 并携带 `reason.failure`）；`provider` → **`config: LlmCallConfig`**。监听旧事件的插件静默失效，必须迁移。
- 官方指南 `v0.4.0-alpha.1/subagent-parent-options/guide.md`：`@deepseek-ai/dsh-subagent` 不再导出 `parentAgentOptionsForDelegation`。
- 官方指南 `v0.3.0-rc.4/subagent-results/guide.md`：子代理调用方与 provider 要移除 **`outputSchema`**、改读最终 assistant 输出或校验任务产物——子代理现在返回的是最终 assistant 输出。

### 7. 🟡 新 core 缝 `ctx.auxiliaryModel` 与新包 `@deepseek-ai/dsh-auxiliary-model`（辅助模型设置）

官方指南 `v0.4.0-alpha.1/auxiliary-models/guide.md`：

- 会话标题、Timeline 报告、模型翻译**默认优先走 DeepSeek Flash**（已登录账号 → API key → 主模型），**会改变哪个 provider 收到会话内容并计费**；自动审查默认仍走主模型。标题两种策略共用一个设置。
- 设置迁移：标题的 `provider`/`model` → `auxiliary-model-session-title` 的 `config.model`；`timeline-experimental` 的 `reportReasoningEffort` → `auxiliary-model-timeline-report` 的 `config.reasoningEffort`；任务模型可写 `primary`｜`auxiliary`｜`{provider, model}`。翻译/cot 翻译的 `provider`：`deepseek-account`/`deepseek-official` → **`llm`**（`bing`/`google` 不变）；字段 `deepseekTimeoutMs`/`deepseekMaxOutputTokens` → `llmTimeoutMs`/`llmMaxOutputTokens`；类型 `PaidTranslation*` → `LlmTranslationSpec`（字面量 `llm`）。**已退役的 Timeline effort 或非默认翻译限额会让插件校验失败、整个插件不启动**，直到改到新字段。
- 能力缝新增 `ctx.auxiliaryModel`（`core`，owner `auxiliary-model`，消费方含 `api-settings-controller`、`session-title-llm`、`translator`、`auto-review` 等）。

### 8. 🟡 `tool-registry-selector` 退役：`@deepseek-ai/dsh-agent-tool-presentation` 删除

官方指南 `v0.3.0-rc.4/tool-registry-selector/guide.md`：

- DSH **不再提供 `@deepseek-ai/dsh-agent-tool-presentation`**；自定义 profile / preset / 插件要**直接写面注册表**：旧 `config.mode: native` → `@deepseek-ai/dsh-tool-registry-native`（host 行 ID `tool-registry-native`）；`ptc` → `@deepseek-ai/dsh-tool-registry-ptc`（行 ID `tool-registry-ptc`）。删掉选择器行与 `config.mode`。
- 症状：新会话选择器里预设消失；**Agent presets** 设置里报 `<id> (@deepseek-ai/dsh-agent-tool-presentation): never started`；PTC 预设报 `waiting for ptcRuntime`。带 base bundle 的宿主复用已有根（`disabled: true/false` 切），没有的用一行匹配的注册表；preset 保留原行 ID、删 `config.mode`。PTC 要求宿主提供 `systemPrompt`、`ptcRuntime`（跑 agent 还要 `workingDirectory`）。
- 配套：`@deepseek-ai/dsh-tools` 拒绝 `mode` 字段；包清单删 `agent-tool-presentation`。

### 9. 🟡 其余官方指南（按目录；每条一行处方）

**`v0.3.0-rc.2/`（7 篇，rc.2 目录已挂）**
- `agent-testing-register`：测试用 `registerTestAgent`（见 §6）。
- `chat-session-stats`：`@deepseek-ai/dsh-client-ui-chat/client` 删 `ChatSnapshot.legacy`、`LegacyConversationSlice`；`AssistantChatData.finalNode`/`FinalAssistantChatData.finalNode` 删 `timing`；共享 `AssistantMessageNode` 类型变；输入框不再从已载消息估算活动量，等第一个 closed step；自带构建若非官方 Web 需提供 `sessionStats`。
- `pi-ai-1-10-model-catalog`：pi-ai 1.9→1.10 删 39 个聊天模型条目、降 6 个 OpenRouter 输出上限、去 3 个模型的推理档；存储的 `modelOverrides` 会被报缺失、新覆盖被拒。
- `pi-image-dimensions`：pi-ai 请求图片未指定维度默认上限 **2000px**（此前不限）——长截图可能降分辨率。
- `session-fork-origin-removed`：**`session.fork` 不再接受 `origin`**；侧会话走 `sidechat.fork`。
- `session-fork-stored-cut`：`session.fork` **只在已存事件处切**，不再继承冷读给崩溃会话补的 `turn/end`；把该事件当 `atSeq` 会被拒。
- `session-persistence-fork-continuation`：`SessionPersistence.create` 的 `parentSource` 以 **`parentSource.continuation`** 传 fork 自己的事件（替换 rc.2 的 `parentSource.events`）。

**`v0.3.0-rc.3/`（5 篇）**
- `exec-host-allowed-hosts`、`exec-host-policy-rename`、`exec-host-workspaces`：见 §4。
- `session-history-events`：Host **移除已弃用的 `session/page` Remote**；会话历史客户端与访问策略改用 **`session/events`**（普通与子代理会话同一时序分页）。
- `workflow-ralph-removal`：见 §3。

**`v0.3.0-rc.4/`（13 篇）**
- `agent-factory-start`、`agent-request-finish-event`、`subagent-results`、`tool-registry-selector`：见 §6/§8。
- `compaction-basic-retain-keys`：`@deepseek-ai/dsh-compaction-basic` **拒绝 `compactionRetries`**；默认把最近对话**引用进 checkpoint** 而不再保留原文尾；`retainRatio`/`retainTokens` 由新 **`retainTail`** 选形态。
- `compaction-summary-output-room`：摘要请求先估输入，输出上限 `min(maxTokens, room − margin)`（`margin = min(32768, room ÷ 4)`）；低于新 **`minSummaryTokens`** 就不发——小窗口策略要么降 `maxTokens` 要么设 `minSummaryTokens`。
- `credentials-required-at-startup`：id 为 **`credentials`** 的 Loader 条目加入启动必须激活名单——激活失败**直接停启动**（此前只警告继续跑）。替换 `@deepseek-ai/dsh-credentials-local` 的自定义 provider 也会受影响。
- `cua-normalized-coordinates`：CUA `mouseMove`/`click`/`drag`/`scroll` 及原始 `cua` 请求**移除 `relative`**（`relative: true` 被拒并提示 `normalized`；`relative: false` 等同省略）；`normalized: true` 用 0–999 千分比窗口坐标。
- `cua-system-input-requests`：macOS/Windows 上未写 `blockSystemInput` 的 profile **默认允许系统输入请求**（模型可见 `useSystemInput`）；每会话首次仍需批准；`cua-mcp` 默认 `elicit` 转交 MCP 客户端，`DSH_CUA_CONSENT=allow` 时自动批准系统键鼠（此前只批应用访问）。
- `forge-worktree-split`：见 §5 末；另 `worktreeUi` 缝 / `client-ui-worktree` 包。
- `session-directory-readers`：Session Controller 包**移除 `/client/directories` 入口**——Client 插件改从 Session 读工作目录。
- `session-persistence-deletion-members`：`SessionPersistence` **新增两个抽象成员**（会话删除）；第三方持久化后端不实现就**编译不过/加载失败**。
- `ssh-connect-timeout`：执行主机 SSH 连接**默认 10 秒超时**，除非 provider 的 `connectTimeoutMs` 设更高。

**`v0.4.0-alpha.1/`（11 篇）**
- `auxiliary-models`、`agent-carrier`、`cordis-associate-colon`、`cordis-event-options`、`workspace-client-environments`、`workspace-environment`、`workspace-identity-by-id`、`subagent-parent-options`：见 §1/§2/§5/§6/§7。
- `job-registry-detach`：`@deepseek-ai/dsh-jobs` 的抽象类 `JobRegistry` 新增 **`detach(id: JobId, caller?: SessionId): void`**，`JobEvent` 联合新增 **`'detached'`** 变体；前台 shell 调用现在以 `attached: true` 注册、**在 `detach()` 之前不出现在 `job.list`/`job_list`**。自定义子类/测试桩要补 `detach` 并在穷举 `switch(event.type)` 里加 `case 'detached':`。
- `new-file-preview-removal`：`ui-sidebar-documentpreview` 的 **`newFilePreview` 设置失效**——代码预览总是打开只读 CodeMirror 查看器，其设置开关被移除。
- `pi-ai-1-11-model-catalog`：pi-ai 1.10→**1.11** 再删 57 个聊天模型、降 30 个模型能力、去 2 个模型的推理档。

**删除的指南（−1）**：`docs/upgrade-guide/v0.2.3-alpha.4/exec-host-ssh-node-runtime/`（`guide.md`/`guide.zh.md`/`guide.i18n.yaml`）三件套整目录删除；SSH 超时主题现由 `v0.3.0-rc.4/ssh-connect-timeout/` 承接。

### 10. 🟡 客户端 primitives 加性导出（+4）

`packages/client/ui-primitives/src/client/index.ts`：

```diff
+ export { FailureNotice, useRetryNotice } from './FailureNotice.tsx'
+ export { useRetryMenu, type MenuRetry } from './useRetryMenu.tsx'
```

纯加性（既有导出零删改）——用 `FailureNotice`/错误态重试菜单的新 UI 可用；老插件零动作。

---

## 行为对照（同一操作在 rc.5 / 0.4.0-alpha.1 的结果）

| 操作 | rc.5 | 0.4.0-alpha.1 |
|---|---|---|
| peer 区间写 `>=0.2.0-rc.1 <0.4.0-0` 装在 0.4.0-alpha.1 上 | 不适用 | **拒载**（`0.4.0-alpha.1` 不在 `<0.4.0-0` 内）→ 上界改 **`<0.5.0-0`** |
| 插件 `inject = ['remote', 'remote.goals']` | 正常关联服务 | 本车仍能跑（`.` 静默归一成 `:`），**无警告**；后续 breaking 版删兼容 → 改 `remote:goals` |
| `ctx.on(ev, fn, true)` | 监听器前置 | 按**普通顺序**注册；tsc 报 boolean 不能赋给 `EventOptions` → `{ prepend: true }` |
| 导入 `agentCarrier` / `parentAgentOptionsForDelegation` | 存在 | **编译不过**（导出已删） |
| 模型可见工具清单 | 含 `workflow`、`ralph` | **不再含**；自定义 profile 里引用它们的行导致缺插件 |
| profile 选中 `@deepseek-ai/dsh-experimental-ralph-bundle` | 正常 | 打开 profile 时被**自动移出已选 bundles** |
| profile 依赖 `@deepseek-ai/dsh-tool-exec-host` | 正常 | 缺插件（包/插件 id 改 `dsh-exec-host-policy`/`exec-host-policy`） |
| `ctx.toolExecHosts` | 存在 | **undefined** → `ctx.execHostPolicy` |
| 在会话里让模型 `change_host` 到已注册但未列入允许列表的主机 | 允许（受 `allowHostSwitch`） | `switch` 风格 **`HOST_NOT_ALLOWED`**；`parameter` 风格拒绝 |
| 旧会话升级前选过执行主机 | 可用 | 调用 **`HOST_NOT_ALLOWED`** → 在新会话继续 |
| 读 `Workspace.path` / `Workspace.status()` | 存在 | **已删**（存储域 v3，workspace 拥有 environment） |
| 旧版 DSH 打开被 alpha.1 重写过的 workspace / schedule 存储 | — | **拒绝读取** |
| `ctx.agents.register(agent)` | 存在 | 删；测试改 `registerTestAgent` |
| 监听 `agent/request-error` | 每次失败触发 | **不再触发**（事件已删）→ `agent/request-finish` + 查 `reason.kind` |
| 给子代理传 `outputSchema` | 支持 | 需移除；子代理返回最终 assistant 输出 |
| 用 `@deepseek-ai/dsh-agent-tool-presentation` 选择注册表 | 正常 | 预设消失/`never started` → 直接写 `tool-registry-native` 或 `tool-registry-ptc` |
| `ctx.on` 事件载荷 `provider` / `failure` | `agent/request-error` 载荷 | `agent/request-finish`：`config: LlmCallConfig` / `reason: FinishReason` |
| `@deepseek-ai/dsh-client-ui-tool` 的 `scopeTarget` 用法 | `agentCarrier(agent)` | `scopeTarget(agent, agent)` |
| 深导入 `JobRegistry` 子类 / 穷举 `JobEvent` | 无 `detach` / `'detached'` | 需补，否则 tsc/运行时报错 |
| 读 `docs/tool-catalog.md` | 39 个工具包行 | **37**（−`tool-ralph`、`tool-workflow`；`tool-exec-host` 行更名并入 `exec-host-policy`） |
| 枚举式 `engines.dsh` 清单 | 写到 `0.3.0-rc.5` | 需补 `0.4.0-alpha.1` 一行；区间式上界抬到 `<0.5.0-0` |

---

## 即时含义（对插件作者）

1. **这是 0.4.0 线的第一个 tag，不是 0.3.0 的补丁**：`alpha` 通道已实际指向它（2026-12-24 实测）。若你的插件声明 `engines.dsh` 或 `peerDependencies` 上界是 `<0.4.0-0`，**在 0.4.0-alpha.1 宿主上会被拒载**——要支持 0.4.0 线就抬到 `<0.5.0-0`；枚举式清单加 `0.4.0-alpha.1`。闸门逻辑零 diff（第 18 个连续同 blob）恰恰最容易让人漏掉这条。
2. **必改（会编译失败或启动失败）**：引用 `dsh-tool-exec-host`/`tool-exec-host`、`dsh-workflow*`/`tool-workflow`/`tool-ralph`/`dsh-experimental-ralph-bundle`/`dsh-client-ui-workflow-run`、`dsh-agent-tool-presentation`、`dsh-tool-exec-host` 包名或 id 的 profile/patch/`package.json`；导入 `agentCarrier`、`parentAgentOptionsForDelegation`、`ctx.toolExecHosts`、`ctx.agents.register`、`ctx.workflowEngine`、`Workspace.path/status()`；自定义 `JobRegistry` 子类。
3. **必查（编译期无感、静默变行为）**：`inject`/`ctx.get`/`ctx.set`/`ctx.provide`/`ctx.isolate`/`ctx.intercept` 里含 `remote.*`/`connection.authentication`/`uiSession.*` 的关联服务键（改 `:`）；`ctx.on/once` 第三参 boolean；监听 `agent/request-error`；靠 `allowHostSwitch` 让模型切主机的流程；靠 `newFilePreview` 开关的代码预览；靠 CUA `relative` 的坐标调用、靠 `blockSystemInput` 默认关的审批流程；pi-ai 模型清单（两轮共删 96 条，`modelOverrides` 被报缺失）。
4. **数据面**：会自己读写 workspace / schedule 存储或 fork 持久化后端的插件要按 §5/§6 迁；升级前备份，降级会被旧版拒读。`SESSION_FORMAT_VERSION` 仍是 4，但 event SHA 换了 5 个、新增 `environment/change`——按 SHA 或白名单分支解析 JSONL 的工具要刷。
5. **DOM 锚再漂**：`data-plugin-config` 行号 `711/761/897/903` → **`578/629/861/866`**，且 `PluginManagerPage` 组件与 CSS Module 大规模重构（`unified.section`/`css.detailSections`/`.detailSection`）——继续只用 `data-plugin-config` 属性选择，别写类名或行号。
6. **可以动的加性面**：primitives `FailureNotice`/`useRetryNotice`/`useRetryMenu`/`MenuRetry`；新槽 9 个（`plugins.bundle.settings`、`plugins.item.preview`、`plugins.section.detail`、`conversation.hero.headline`、`conversation.hero.workspace.mark`、`conversation.input.model.teamIcon`、`sidebar.workspaces.header.action`、`workspace.dialogs.directoryFlow`、`sidebar.right.tab.document.office.pdf.action`）；新缝 `ctx.auxiliaryModel`、`ctx.execHostPolicy`、`ctx.worktreeUi`。注意 **`connectors.actions` 槽已删**——注册它的会静默失效。

---

## 未核实项（PENDING，不编数）

- **未在真机 / 真实模型端到端上跑**任何一条 alpha.1 行为（Cordis `:` 归一、boolean prepend 变为普通顺序、workflow/ralph 工具缺席、`HOST_NOT_ALLOWED`、workspace v3 读写、`agent/request-finish` 派发）：结论来自 tag 间 `git diff`/`git grep`、源码计数与 36 篇官方指南文本；本机未启动宿主、未跑宿主测试套件。
- **浅克隆限制**：本仓 `--depth=1` 浅拉，rc.5 与 alpha.1 tag 间 diff 可用，但**本车内部提交数不可考**（浅克隆下 tag 为单提交 graft），不写 commits 数；「某内容是否存在于更早历史」亦不可判。
- **`vendor/cordis/src/` 6 文件 +58/−36 的逐行行为**只按三篇官方指南描述，未逐行审计；`vendor/loader`、`vendor/im/*` 的其余改动（80 files / +4612/−666）未逐条析成卡，只登记「vendor 不再是纯版本串」。
- **包增删的「改名」判定**：`tool-exec-host` → `exec-host-policy` 按官方指南定为改名；其余 7 个删除包/6 个新增包按 `package.json` 的 `name` 集合差集计，未做代码相似度改名检测。
- **`locale` 面**：sync.mjs 只报 `locale` 零事实变化，未逐语种核对新增键。

---

## 复核命令（只留跑法模板，命令体不复制）

> 命令体的唯一真源是 `maintenance/skill-anchor-map.yaml` 的 `evidence`（alpha.1 段 6 张卡）——跨仓直达 [skill-anchor-map.yaml](../../../dsh-docs-deliverables-skill/maintenance/skill-anchor-map.yaml)。数值结论的主位 见 `plugin-framework/v0.4.0-migration.md` §1。

```bash
cd <ws>/deepseek-harness
R=dsh-v0.3.0-rc.5      # 基线 tag
T=dsh-v0.4.0-alpha.1   # 目标 tag（本页）
# 1) 定位：git tag --list 'dsh-v*' --sort=-v:refname
# 2) 取任一探针：把 anchor-map evidence 行里的裸 tag 换成 "$R" / "$T"，例：
git rev-parse "$T:packages/boot/app-boot/src/plugin-compatibility.ts"
# 3) 照 evidence 行尾注释核对期望（# 2e4ca5736a77 / # 450 / # 318 …）
```

---

## 时间线

- `2026-12-23 21:11:00 +08` — `dsh-v0.4.0-alpha.1` tag（`e018ed8b99eca2bef24dcd5299146e4e9ab002c4`，PR #11071）
- `2026-12-24` — npm 实测：`latest` = `0.3.0-rc.4`、`next` = `0.3.0-rc.5`、`alpha` = `0.4.0-alpha.1`
- `2026-12-24` — 本页登记（第十四轮同步后半；基线 `dsh-v0.3.0-rc.5`，缺口 1 个版本）
- 车次体量（files / +− 行）不在此复述 → 见 `plugin-framework/v0.4.0-migration.md` §1
