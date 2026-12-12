# Source Analysis

DeepSeek Harness 源码深度解析。按版本快照组织，每个版本包含架构分析、Breaking Changes、插件迁移指南。

## 版本矩阵

| 版本 | 目录 | 提交数 | 重要性 | 内容 |
|------|------|--------|--------|------|
| v0.1.0-rc.5 | `v0.1.0-rc.5/` | — | ⭐⭐⭐ | 14 篇：架构总览 + 12 模块详解 + 开发模板 |
| v0.1.0-rc.7 | `v0.1.0-rc.7/` | — | ⭐ | 首个可用 tag，与 rc.5 架构一致 |
| v0.1.1-rc.2 | `v0.1.1-rc.2/` | +207 | ⭐⭐ | 首个稳定版，增量改进 |
| v0.1.2-rc.1 | `v0.1.2-rc.1/` | +1735 | ⭐⭐⭐⭐⭐ | **大重构**：Session V2、runtime→store、Apiproxy→Remote |
| v0.1.3-alpha.2 | `v0.1.3-alpha.2/` | +644 | ⭐⭐⭐ | Settings 命名空间变更、Permission Presets |
| v0.1.5-alpha.1 | `v0.1.5-alpha.1/` | +563 | ⭐⭐⭐⭐⭐ | **Sidebar 重写**、Session V3、Electron 桌面、Token Meter 扩展、Permission Presets 统一、LLM Adapter 7 方法、子代理目录 |
| v0.1.5-rc.1 | `v0.1.5-rc.1/` | +140 | ⭐⭐⭐⭐⭐ | 反馈对话框 + 产物卡片 + 文档预览 + 共享图标 |
| v0.1.5-rc.2 | `v0.1.5-rc.2/` | +2 | ⭐⭐ | 反馈对称化 + 交付物 UI 精化（backport） |
| v0.1.6-alpha.1 | `v0.1.6-alpha.1/` | +800 | ⭐⭐⭐⭐⭐ | **四个新能力族**（ssh / ptc-runtime / browser-use / computer-use）、e2b 与 code-runtime 退役、三个默认值收敛、公共包 manifest、profile 解析代际化、侧栏终端 |
| v0.1.7-rc.1 | `v0.1.7-rc.1/` | +2504 | ⭐⭐⭐⭐⭐ | **会话格式 V4**、**设置机制换代**（`installSection` 删除 + `.volatile()` + `settings.yaml` 移除）、**插件清单契约换代**（patch 数组化、`patchReload` 移除、peer 范围强制、本地化显示元数据）、`deliverables` 与 `document` 两个新顶层包组、语音输入族 |
| v0.1.7-rc.2 | `v0.1.7-rc.2/` | +335 | ⭐⭐⭐ | 账号体系拆 providers（account / api-key）、LLM 中途动态工具更新（beta wire）、可配置快捷键回归、Schedule 与 user-questions 两条激进主线撤回、prompt 经济学（标准 preset 首轮 −1918 tokens） |
| v0.2.0-rc.1 | `v0.2.0-rc.1/` | +261 | ⭐⭐⭐⭐ | **Schedule 可选 bundle 化**（默认组合裁剪）、**OTel 统一上报**（`ctx.otel` 共享服务 + 字节限额 + 端点迁移）、**productAnalytics**（desktop-only）、Session Log 上传开关（volatile 热更新）、`ToolCallRecovery`（step 失败保守恢复）、`displayTitle` 空串语义；**无 API breaking，但 peer 世代门槛挡住 0.1.7 线插件** |
| v0.2.0-rc.2 | `v0.2.0-rc.2/` | +187 | ⭐⭐⭐ | **计时提问 two-settlements**（`ask_user_question` `mode: 'timed'` + 迟到回答经 steer 入会话，same-version 持久化承认）、桌面 CLI 命令原生菜单管理、Windows ACL 单次运行诊断+修复、模型选择器模糊搜索 + 粘性分组头、长会话/鲸鱼动画降开销、Schedule 提醒框架化首行；**插件契约零 diff，rc.1 迁移清单原样适用** |
| v0.2.1-alpha.1 | `v0.2.1-alpha.1/` | +266 | ⭐⭐⭐⭐ | **Schedule 换挂载制**（rc.1 的 opt-in bundle 退役 → Web 组合全 profile 挂载 + preset 声明 `time-context`/`schedule_*` 四工具，新包 `tool-schedule`，子代理 `toolFilter.deny` + service 结构化拒绝）、**Claude Code mods 桥**（新能力族：`defineMod` 把 Anthropic mods 跑成 DSH 插件 + AbovePrompt band + Web band）、**runtime invariants 全家删除**（包/符号/`*/invariant` 导出/sdk-minimal 5 行）、**子路径插件显示面换代**（`<subpath>/icon` + locale meta，不再读 `<subpath>/package.json`）、**插件运行时解析刷新 + HMR 包配置过期**（装包/启停即时生效，覆盖安装仍需重启）、Session 检查器族（`session-inspector` + `inspector-profile`）、composer stats dock 拆 `activity`/`usage`；**4 包新增 / 1 删 / 1 改名（schedule-bundle→inspector-profile）；peer 校验/manifest/settings/会话 V4 零 diff，无新增持久化承认；官方升级指南 4 篇** |
| v0.2.1-alpha.2 | `v0.2.1-alpha.2/` | +669 | ⭐⭐⭐⭐⭐ | **子代理激活统一化**（删 `backgroundMode`/`run_in_background`，委派统一返 `{kind:'activation'}`，in-process-driver 退役）、**Working directory 能力缝**（新 `ctx.workingDirectory`/`ctx.worktrees`，接替 `{{cwd}}` 与子代理 `cwd` 配置键）、**session-title provider 换代**（三导出删除，改直注 `ctx.sessionTitle.register()`）、**BundleInfo 新增必填字段** `official`/`availability`、**Web 监听信任面换代**（`webRuntime`→`webStartup`，拒通配 host）、SSH/PTC `launch` 换代（protocol 2）、推理翻译族（`ctx.translator`/`ctx.cotTranslation` 新缝）、能力包重组 + 5 个 `*-bundle` 打包制（装包≠挂载）；3226 files +114987/−28177；**peer 闸门 / settings 核心 / cordis / schemastery / HMR 过期机制零 diff**，`SESSION_FORMAT_VERSION` 保持 4 但 **5 条同版本加性承认**；**官方升级指南 20 篇、指南级 breaking 10 条** |
| v0.2.1-alpha.3 | `v0.2.1-alpha.3/` | +852 | ⭐⭐⭐⭐⭐ | **Remote 访问 RBAC**（新缝 `ctx.remoteAccess`，typert Remote 统一定义 + principal 链）、**CUA 桌面操作成建制**（新双包 `experimental/cua(-macos)`，204 提交）、**JSONL 持久化改插件命名空间**（无默认导出）、**JobId 换代**（`<kind>-<short-uuid>`，删 `executionId`）、**子代理 `persona`/`toolFilter` 拒绝**（改 `agentPreset`）、`installBundle` 报 `already-installed`、**凭据优先级反转**（存储 > env）、非页面 Connection 默认 `interactions:'none'`、槽位家族换代（`conversation.message.images`→chat 家族，+5 槽）；**闸门本段零 diff**；指南 14 篇；3311 files +120978/−16632 |
| v0.2.1-alpha.4 | `v0.2.1-alpha.4/` | +89 | ⭐⭐⭐⭐⭐ | **兼容性闸门换代**：`engines.dsh` 成为首要判据（存在即独裁、忽略 dsh peers；`workspace:` 被拒；非字符串=拒载）、`PluginCompatibility.peers`→`requirements`——**0.1.7 以来「只读 peers」铁律作废**；插件市场族进门（5 新包 + `ctx.pluginMarket` 缝 + `plugins.tab` 槽）；跨宿主 release 的插件更新不自动应用 + 重载提示；功能预览标准化、斜杠 chip、Linux 沙箱加固、no-top-level-await 门禁；指南 1 篇 |
| v0.2.1-alpha.5 | `v0.2.1-alpha.5/` | +36 | ⭐⭐ | 收尾打磨段：账号通知契约放宽（`AccountBonusNotification` 元数据可选未校验、`orderId` 任意串、空 `expiresAt`=永久）、新槽 `conversation.input.model.label`、PTC 指令组合化 + persona 回补、斜杠菜单随 plugin manager 刷新；0 包增删改；无新持久化承认；指南 1 篇 |
| v0.2.1-rc.1 | `v0.2.1-rc.1/` | +4 | ⭐ | **纯版本 bump**：355 个 package.json 版本行，零代码面变化；对插件唯一意义是 runtime 字符串变 `0.2.1-rc.1` 的命中判定；含 0.2.0-rc.2→0.2.1-rc.1 全程缝隙总账 |
| v0.2.1-rc.2 | `v0.2.1-rc.2/` | +9 | ⭐⭐ | 功能补丁车：**2 新包**——`web-deepseek-api`（DeepSeek Search/Fetch API，既有 `ctx.web` 缝 provider，settings 开关后）+ `ui-deepseek-model-label-1017`（Flash 1017 徽章，成 `conversation.input.model.label` 槽首个官方 occupant，replaceRisk 升 `shadows-shipped-ui`）；闸门/settings/vendor/slot 结构**零断裂**（探针 13 列与 rc.1 逐项全等）；+1 同版本承认 deepseek-search-thinking；指南 0 篇 |
| v0.2.1-rc.3 | `v0.2.1-rc.3/` | +6 | ⭐⭐⭐ | 导航条目自定义功能车：**1 新包** `client/ui-entry-customization`；三域（左侧栏面板/View 页签/guide 卡）条目用户可钉选/隐藏/收进 More，**slot +3**（`*.actions` 行槽，0 删 0 改名）；**New Session 空白会话复用**（`startSession`/`openWorkspace`/`connectWorkspace` 签名不变语义变，官方指南 1 篇）；DeepSeek API-key 路由改跟随官方 `/models` listing（新 additive volatile 键 modelsTimeoutMs/modelsMaxAgeMs）；闸门/settings/vendor/缝/会话 V4 零 diff，无新承认 |
| v0.2.1-rc.4 | `v0.2.1-rc.4/` | +9 | ⭐⭐ | 纯修复车：369 文件中 349 仅版本行，实质 20 文件三主题——①View 页签 tooltip 改估算溢出才出现 + More 按钮文案不再含当前视图名（**locale 键 session.moreViewsCurrent 删除**）；②ACP stdout 保留给协议消息×2（账号目录诊断 stdout→stderr；MCP 未宣告 resources 的服务器列表短路空页不触服务器）；**契约面（闸门/settings/vendor/缝/槽/docs 整目录）零 diff**，指南 0 篇，配对探针 14 列与 rc.3 全等 |
| v0.2.1-rc.5 | `v0.2.1-rc.5/` | 待考 | ⭐⭐⭐ | **契约精化车（0.2.1 线现尾版，PR #7572）**：368 文件中 349 仅版本行，实质 19 文件（含 3 语 guide + 3 语 README + 13 源/测）；**唯一作者面向 breaking** = slot `conversation.chat.reasoning.body` 的 `ReasoningBodyOwnerProps` **新增必填 `rawText: string`** + `text` 字段**语义反转**（从原始模型输出 → Chat 处理后展示文本）；`ReasoningContentInput` **不再 `extends ReasoningBodyOwnerProps`**（字段独立化，Factory 签名不变）；新增内部模块 `reasoning-text.ts`；官方 cot-translation 示范迁移（只改 JSDoc、代码 `props.text` 不动，因其本即展示文本消费方）；**闸门/capability-seams/slot key 集合/settings 核心/vendor/docs-persistence 零 diff**；**官方升级指南 1 篇**（目录 `v0.2.1-rc.4/reasoning-body-props/`——按迁移源命名）；**commit 数浅克隆 graft 下不可考**，同三元组 caret 免动、枚举串需加 rc.5 行 |
| v0.2.2-alpha.2 | `v0.2.2-alpha.2/` | 待考 | ⭐⭐⭐⭐⭐ | **0.2.2 线首个已发布 tag（原 master tip `f3803c9697`，2026-10-28，npm 挂 `alpha` 标）——换代级大段，本目录仅动态登记、四件套未做**：树级 7242 files +311k/−696k（commit 数浅克隆下不可考）；闸门两文件仍零 diff；能力缝 +50 行（forge/liveshare/action-cards/pluginRecommendations/cuaAccess/headlessStartup 新缝族）；≥26 新包（forge 族/tool-executor 拆分/message-quotes/file-drag 等）；upgrade-guide **集中补挂 +39 篇**（含 rc.2×31、rc.3×6、rc.4/model-listing-refresh）；**⚠ 0.2.2-alpha.1 在 git/npm 均不存在（未对外发布）**；SESSION_FORMAT_VERSION 仍 4 |
| v0.2.2-alpha.3 | `v0.2.2-alpha.3/` | 待考 | ⭐⭐⭐⭐ | **0.2.2 线第二版（`05b1cae8db`，2026-11-03，npm `alpha` 标现指此版）——功能交付段、无兼容面换代**：a.2→a.3 树级 2315 files +87k/−27k；闸门/slot-catalog/持久化/设置核心**零 diff**；能力缝 +6/−3（新 `ctx.sessionLogDeepSeek`）；+3 新包（ui-context-menu/ui-file-actions/fs-patch）；**17 篇官方指南新增**（13 篇 v0.2.2 线、4 篇 rc 补挂）；**行为 breaking ×1**：`fs-observation-policy` 默认关闭（write/edit 不再强制先 read）+ `apply_patch` 工具进门；SDK `onUserQuestion` 返回值加宽（+`{cancelled:true}`）、`RunResult.finishReason` 新增；Schedule 公共类型面重写；cordis loader/include 换代；`next` 标已指 0.2.2-rc.1；SESSION_FORMAT_VERSION 仍 4 |
| v0.2.2-rc.1 | `v0.2.2-rc.1/` | +0 | ⭐ | **纯版本 bump（PR #7870，`66491b05e3`，2026-11-04）——曾接掌 npm `latest`（2026-11-04 从 0.2.1-rc.5 切换至此；2026-11-19 起由 rc.5 接替）**：387 个 package.json 版本行从 0.2.2-alpha.3 改 0.2.2-rc.1，零代码面变化；对插件唯一意义是 runtime 字符串变 `0.2.2-rc.1` 的命中判定（枚举式清单需加行，caret 免动）；功能面即 alpha.3，见其 README |
| v0.2.2-rc.2 | `v0.2.2-rc.2/` | 待考 | ⭐⭐⭐⭐⭐ | **大重构车（`ddac96760b`，2026-11-11，PR #8277）**：4645 files +160,844/−58,399；**桌面 Host cookie 431 根因修复**（`removeLegacyHostCookies()` + welcome 通道改直传，cookie 忽略端口导致 `dsh-auth-*` 累积撞 maxHeaderSize）；**capability-seams 8 面重排**（`officeToPdf`→`officeKit`、新 `ctx.mcpManager`、`deepseekAccount` seam→service、agent-team experimental→team 且语义收缩、web provider 去 exa/perplexity）；包 **+6/−5**；`persistence-catalog` +345（`team/mode` 事件、`refusal`/`retry` 联合值）；指南集中补挂 47 篇；**闸门/slot-catalog 零 diff**，SESSION_FORMAT_VERSION 仍 4 |
| v0.2.2-rc.3 | `v0.2.2-rc.3/` | 待考 | ⭐⭐ | **小补丁车（`38a6a5c965`，2026-11-13，PR #8397）**：515 files +10,988/−669；实质 135 文件 +10,474/−289；**唯一功能** = 新实验服务 `ctx.deepseekChatImport`（`packages/experimental/deepseek-chat-import`，owner-only 聊天导出导入，非 owner 抛 `deepseekChatImport/owner-only`）；缝 +4 行 / 持久化子系统文档 +19 行；**闸门/slot/桌面/src 零 diff**；指南 0 篇 |
| v0.2.2-rc.4 | `v0.2.2-rc.4/` | 待考 | ⭐⭐⭐ | **单主题修复车（`3f321d32bfe3`，2026-11-17，PR #8666）**：395 files +579/−429，其中 380 仅版本行，**实质 15 文件 +199/−49**；**唯一作者面向 breaking** = DeepSeek 内容拒答从 `MALFORMED_RESPONSE` 独立为 **`CONTENT_REFUSED`**（新增错误码、拒答前先 yield usage 再 throw、附带 `stop_details.explanation`）；伴生 liveshare 隧道 worker 透传 `ELECTRON_RUN_AS_NODE` + 测试时钟相对化 + 新增 `deepseek-content-refusal` 快照；**闸门/seams/persistence/slot/vendor/lock 全零 diff**；指南 +1 篇（`v0.2.2-rc.3/deepseek-refusal-code/`） |
| v0.2.2-rc.5 | `v0.2.2-rc.5/` | 待考 | ⭐⭐⭐⭐ | **搜索默认值换代车（`9c2670d3bce5`，2026-11-18，PR #8728，0.2.2 线现尾版）**：433 files +917/−594，其中 380 仅版本行，**实质 53 文件 +537/−214**；**base 组合删掉 `searchProvider: deepseek-search-api`**，`dsh-web` 改为按模型路由自动选（`deepseek-official`/`deepseek-account` 路由 → `deepseek-official` Messages 搜索无按次费用；其他路由与模型请求之外 → `deepseek-search-api`）；`WebSearchRequest` 新增可选 `llmProvider`，`tool-web` 从 `session.requestContext().provider` 填充；设置页 `providerLegacy` 8 语改名（旧版→服务端搜索）+ 新键 `searchAutoHint`；Messages provider 支持条目自带 `snippet`；**闸门/seams/persistence/slot/vendor/lock 全零 diff**，指南 +1 篇（`v0.2.2-rc.4/web-search-deepseek-model-default/`）；**2026-11-19 起 npm `latest` 已由 rc.1 上提至本版（`latest`=`next`=rc.5）** |
| v0.2.3-alpha.1 | `v0.2.3-alpha.1/` | 待考 | ⭐⭐⭐⭐⭐ | **0.2.3 线开线·跨线重组车（`d98f5d685192`，2026-11-22 00:45 +08，PR #8945）**：7260 files +302,202/−83,093（vs 0.2.2-rc.5，主干积累整体进线），实质 6845 文件；**包结构大重组 47 包级变动**——新 `connector/` 域 9 包（dingtalk/feishu/linear/notion/tencent-docs/tencent-meeting/wecom/cli-account/upstream-skills）、experimental 五个 UI/推荐包转正进 `client/`+`extensions/`、`credentials/deepseek-account`→`account/{deepseek-account,deepseek-auth}`、新 `host/authentication-{token,desktop}`、+`session/session-persistence-sqlite`、`mcp/mcp-account`、`util/text-search`、`experimental/{cua-mcp,cua-windows,forge-gitlab,timeline}`；删 `tool-working-directory`/`ui-settings-plugin-inventory`/`ui-settings-plugins`/experimental 5 包；**engines.node 地板抬升** `>=24.9.0`→`^24.22.3 \|\| >=26.13.1`（undici 2026-11 安全修复）；**capability-seams 重写** +89/−26（新缝 `ctx.deepseekAuth`/`ctx.cliAccounts`/`ctx.connectorAccounts`/`ctx.cuaPrograms`/`ctx.sessionStatus`/`ctx.upstreamSkills`/`ctx.mcpAccounts`/`ctx.mcpClientHost`/`ctx.remoteConnection`/`ctx.connection.authentication`）；**persistence-catalog +473/−203**（新 `event:workspace-root/change`、`event:action-cards/decision` log-only 节；`user/message`/`system/message`/`developer/message`/`agent/inbox/spliced`/`session/title-llm-request` 五类 event SHA 重算=载荷形状变化）；base 组合 +`deepseek-auth`/`cli-account`/`upstream-skills` 三服务、−`tool-working-directory`；**slot-catalog 换 blob**（`617b47fe2f29`→`499e54817fd3`：新槽 `conversation.chat.aside` + keyDomain 增 `reference.addToChat`）；**闸门零 diff（blob `2e4ca5736a77` 跨线保持）**、SESSION_FORMAT_VERSION 恒 4、error.ts 零 diff（无新错误码）；**指南 145→200 篇（+55）**——主干积累 55 篇整批落地，分布在 `v0.2.2-rc.1`(5)/`rc.2`(13)/`rc.3`(21)/`rc.4`(2)/`rc.5`(14) 五个目录（初版误记「54 篇、两个目录」，2026-11-27 修正），**这 55 篇才是本车最被低估的作者面向断裂面**：Cordis 4.x 七项 API 换代（`ctx.root`→`ctx[Context.root]` 等，`symbols.root` 0→3）、七个包子路径删除、**客户端 CSS 类名 `_<local>_<hash>`→`<hash>_<local>` 与 `data-plugin-css`→`data-plugin`+`data-path`（4→0 / →53）**、**`settings.plugins.tab` 槽与两个设置页包删除**、工具面换代（删 `working_directory`/`create_worktree`、增 `exit_worktree`、`list_agents` 形状变）、`SkillError`+`SKILL_INVALID_DEFINITION` 新增（7→64） |
| v0.2.3-alpha.2 | `v0.2.3-alpha.2/` | 待考 | ⭐ | **运行时统一车（`4b399c39a6d1`，2026-11-22 16:50 +08，PR #8961）**：488 files +806/−707，实质 75 文件；**`packages/` 实质仅 3 文件且全为注释措辞跟进**（app-boot/resolver.ts、boot/hmr/package-manifest.ts、ptc-runtime-node/vm-modules.ts——"supported Node releases use v2; below the supported floor" 口径统一），**但构建/发布工具实质变更**（桌面 lock Node 24.21.0→24.22.3、Electron 44.7.0→44.11.5、Python SDK exe 钉死 Node、`run-gates` 重闸改显式 `DSH_NODE_COMPAT_BUILD=1`、undici 三档钉安全版）→ **「零行为变化」口径已于 2026-11-27 修正**；**+1 官方指南 `v0.2.3-alpha.1/node-24-22-3/`**（**挂 alpha.1 目录但本车才落地**——又一例「指南落地晚于变更」）；**闸门/seams/persistence 与 a.1 同 blob**；npm `alpha` 接掌本版 |
| v0.2.3-alpha.3 | `v0.2.3-alpha.3/` | +1150 | ⭐⭐⭐⭐⭐ | **0.2.3 线首个功能大车（`841f76d3c5`，2026-11-28 19:40 +08）**：6033 files +249458/−32204（排 package.json 后 5582 实质，**非 bump**）；**客户端运行时 React 18→19**、三个 Client 包（`ui-primitives`/`ui-slots`/`ui-dockkit`）转 `immediately` 动态插件包（值导出迁 `<pkg>/client`，包根只余 `apply(){}` stub）、内置 General Settings 行迁 **group item 槽**（slot +12/0）、新错误码 **`INVALID_TOOL_ARGUMENTS`**（+1/0 删）进默认重试表、capability-seams +8/0（connectors/environments/im/piAiProviders/readAloud/sharedTexture/textToSpeech/tools.execute）、包 406→428（tool-executor→tool-registry、tool-office→tool-document 改名）、指南 201→231（+30）；**闸门 blob `2e4ca5736a77` 零 diff、SESSION_FORMAT_VERSION 仍 4、engines.node 值不变** |
| v0.2.3-alpha.4 | `v0.2.3-alpha.4/` | +737 | ⭐⭐⭐⭐⭐ | **Session 数据层拆包车 + Cordis 派发语义车（`da0d984253`，2026-12-05 20:54 +08）**：737 commits / 4005 files / +141102 / −30538；**`@deepseek-ai/dsh-session` 不再是插件**（纯库，无 `apply`），服务提供者拆成新插件 **`dsh-session-store`**（组合行写旧包 → `invalid plugin, expect function or object with an "apply" method`；`/surface`/`/fork`/`/locale/*.json` 子路径删除）；**Session 构造改 `ctx.sessionData`**（新包 `session-data` 抽象 + `session-data-persisted` 提供者；`Session.create`/`fromRestore`、`SessionStore.create/prepare/fork` 与四个 Options 类型全删，`foldRequestHeader` 删除）；空 `seed: []` 不再写 `session/end-seed`（seq 全体 −1）；**Cordis `ctx.emit()` 跑完全部监听器并聚成 `AggregateError`**、派发中被移除的监听器不再执行；slot **+2/−1**（+`conversation.chat.user-actions`、+`conversation.session.panel.activity.icon`，删 `conversation.session.panel.indicator`）、chat node 改由槽 props 供 `usePresentation`（`PresentationInjected` 删）；`ToolExecution.parent`→`{ token, environment }`；Remote 重排（`session.modelCatalog`→`models.catalog`、`session/{canOpenWorkspacePath,…}`→`desktopFiles/*`、messageFeedback 只认活会话）；capability-seams **+10/−1**（删 `ctx.sessionFileReferences`）；pi-ai 1.3→1.8、执行环境协议 1.0、PTC `ptc-runtime/state-lost`；包 428→444（+16/−0，含 `client-ui-react` 模块表行）；指南 231→255（+24，挂 `v0.2.3-alpha.3/` 目录）；**闸门 blob 11 tag 连续同一、SESSION_FORMAT_VERSION 仍 4、engines.node 值不变** |

| v0.3.0-alpha.1 | `v0.3.0-alpha.1/` | +744 | ⭐⭐⭐⭐⭐ | **执行宿主改名车 + Session 状态层上移车（`741a7ae1a55f`，2026-12-11 20:59 +08，PR #10340）**：744 commits / 3763 files / +156644 / −34699；**跨 minor 开线**（0.2.3-alpha.4 → 0.3.0-alpha.1）。**`environment*` 全族改名 `exec-host*`**——包名（`dsh-environment`→`dsh-exec-host`、`-local`/`-ssh`/`-ssh-config`、`tool-environment`→`tool-exec-host`、`client-ui-environment`→`client-ui-exec-host`、`fs-env`→`fs-exec-host`）、插件 id、缝（`ctx.environments`/`environmentOption`/`toolEnvironments` → `ctx.execHosts`/`execHostOption`/`toolExecHosts`）、事件 `exec-hosts/change`、错误码 `ENVIRONMENT_*`→`EXEC_HOST_*`/`HOST_*`、错误类 `HostUnsupportedError`/`HostUnavailableError`、工具契约 `ToolDefinition.environment`→`host`、`ctx.tools.setEnvironments`→`setHosts`、持久字段 `data.environment`→`data.host`、投影 `workingDirectoryHost`/`toolExecHost`、SSH daemon 路径 `~/.cache/dsh/daemon/daemon-1.js`；**Session State Map 迁入 `ctx.sessionData`**（`register` 取代 `evaluateState`，投影 checkpoint 六方法与 `ProjectionCheckpoint*` 删，`SESSION_STATE_UNREGISTERED` 新码）；**Agent 创建改 `ctx.agents`**（`AgentLoop.createAgent/resume/createFromData` 转 private，`CONFIGURED_AGENT_IDENTITIES_KEY` 与 `agent-loop` 的 `agents` 配置**删除即校验失败**）；**`ctx.sessionActivities`→`ctx.sessionPanelActivities`**（三包删内部 prop 类型再导出）；slot **+5/−0**（`conversation.chat.selection-actions`、`conversation.session.panel.activity.item.{content,details,status}`、`devtools.bottom.tab`）；seams **+6/−3**；`SessionOrigin` 加 `'rewind'`、`workspace-root/change` 加 `host?`、`user/message` 加 `latest-reminder` 归属 → **7 个 persistence SHA 换值**；pi-ai 1.8→**1.9**（目录 22 删/55 增）、PTC 协议 5→**6**、app-cast 帧率 30→15、Forge 两联合类型加 `'tool-missing'` 且 `ForgeViewerQuery` 补三必填；DeepSeek chat 导入 bundle 退役（改挂 `web-app`，上限 512 MiB→5 GiB，`archive`→`archiveFd`）；新 `working-directory-context` 承接 CWD 行；包 435→445（+18/−8）；指南 255→277（+22，**挂 `v0.2.3-alpha.4/` 目录、落地在本车**）；**闸门 blob 12 tag 连续同一、SESSION_FORMAT_VERSION 仍 4、engines.node 值不变**——但 `>=0.1.0-rc.8 <0.3.0-0` 的**上界已不再覆盖本车** |
> **未覆盖的中间版本**：`dsh-v0.1.5-rc.3`（3 commits）、`dsh-v0.1.6-alpha.2`（887）、`dsh-v0.1.7-alpha.1`（1299）、`dsh-v0.1.7-alpha.2`（162）尚无独立目录。`0.1.7-rc.1` 的文档已把 `0.1.6-alpha.1 → 0.1.7-rc.1` 的 2504 commits 全部纳入（区间包含上述中间版本）；`0.1.7-rc.2` 至 **`0.2.1-rc.5`** 各线尾版均有独立目录。**0.2.0-rc.2 → 0.2.1-rc.5 全线无分析空白**。0.2.2 线：a.2/a.3/rc.1/rc.2/rc.3/rc.4/rc.5 均有登记目录（**a.2/rc.1 为动态登记，rc.2/rc.3/rc.4/rc.5 已逐车核实**）。0.2.3 线：**alpha.1/alpha.2/alpha.3/alpha.4 已逐车核实**（2026-11-22 八轮；2026-11-27 九轮按完整克隆二次核对，**修正 alpha.2「零行为变化」口径**；2026-11-30 十轮 alpha.3；2026-12-07 十一轮 alpha.4）。**0.3.0 线：alpha.1 已核实**（2026-12-11 十二轮）。**现 `latest`=0.2.2-rc.5、`next`=0.2.2-rc.5（0.2.2 线尾，稳定通道未动）、`alpha`=0.3.0-alpha.1——2026-11-22 起 alpha 通道由 0.2.2-alpha.3 换代至 0.2.3 线，2026-12-11 再换代至 0.3.0 线；稳定通道仍在 0.2.2 线尾**。

> **⚠ 主干（master）不是版本节点，勿据其写白名单**：上游 `master` 已推进至 `4b399c39a6`（2026-11-22 16:50 +08，merge release-dsh-0.2.3-alpha.2，PR #8961）——**merge 完成态：master tip 与 `dsh-v0.2.3-alpha.2` tag 同 commit**，0.2.3 线内容（原七轮观察的「rc.5 分叉 5537 files、18 新包」在研树）已全部随 alpha.1/alpha.2 进线兑现，本轮**无在研分叉可观察**。判据不变：无 tag 不入枚举、不进矩阵；master 只作「接下来会有什么」的观察，永不作白名单依据。

> 版本变更详情（0.1.1→0.1.5 完整提交级记录）参见 [dsh-015-notes.md](../dsh-015-notes.md)。

## 关键 Breaking Changes 速查

| 版本跳跃 | 影响级别 | 核心变更 |
|----------|---------|----------|
| rc.7 → 0.1.1 | 🟢 低 | 无 breaking changes |
| 0.1.1 → 0.1.2 | 🔴 高 | client/runtime→store、Session V2、Apiproxy→Remote、CallId→ToolCallId |
| 0.1.2 → 0.1.3 | 🟡 中 | settingsNamespace()→字符串、Permission Presets |
| 0.1.3 → 0.1.5 | 🔴 高 | Session V3 surface node、Sidebar 完全重写、Inbox 投影重构、Token Meter 扩展、Permission Presets 统一、LLM Adapter 7 方法 |
| 0.1.5-rc.1 → rc.2 | 🟡 中 | `toggle`→`retract` 接口变更、Like 也走对话框、图标数据化 |
| 0.1.5-rc.2 → 0.1.6-alpha.1 | 🔴 高 | `packages/e2b` 与 `code-runtime` 退役、`DshManifest` 公开面收窄、会话事件同步读取废弃、profile 解析代际化（**升级包后必须重启**）、`ralph` 默认关闭、Session 日志上报默认开启、headless `--session-id` 语义收紧、DeepSeek 默认协议改 Messages |
| 0.1.6-alpha.1 → 0.1.7-rc.1 | 🔴 高 | **`settings.installSection()` 删除**（无垫片）、**`settings.plugin.item` 席位移除**、**`$DSH_HOME/settings.yaml` 移除**、**`@deepseek-ai/dsh*` peer 范围强制校验**（不是 `engines.dsh`）、`dsh.profile.patchReload` 移除、HMR 包改名 `cordis-plugin-hmr` → `dsh-hmr`、**会话格式 V3 → V4（不可回退）**、`agent-team-web-profile` 整包删除、DeepSeek 彻底 Messages-only（存量 `protocol` 键硬失败） |
| 0.1.7-rc.1 → 0.1.7-rc.2 | 🟢 低 | 无 API breaking；账号 providers 拆分与动态工具更新均为增量，会话格式保持 V4 |
| 0.1.7-rc.2 → 0.2.0-rc.1 | 🟡 中 | **peer 世代门槛**（`>=0.1.7-rc.1 <0.2.0-0` 的插件在 0.2.0-rc.1 宿主上**安装被拒**，除非精确版本豁免）、**Schedule 默认组合移除**（引用 `time-context`/`schedule`/`ui-schedule` 的 patch 报 `entry not found`）、**`displayTitle` 可能为空串**（不再兜底 project basename / Session id）；manifest / settings API / 加载器 / HMR / slot / 会话格式 V4 **全部未动** |
| 0.2.0-rc.1 → 0.2.0-rc.2 | 🟢 低 | 无任何插件契约变化（peer 校验 / manifest / settings / 加载器零 diff，会话格式保持 V4）；新增 `ask_user_question` `mode: 'timed'`（**opt-in，默认组合不变**，same-version 持久化承认 `2026-09-21-user-question-reply`）、Schedule 提醒首行框架文案、模型选择器/桌面 CLI/ACL 修复；rc.1 迁移清单原样适用 |
| 0.2.0-rc.2 → 0.2.1-alpha.1 | 🟡 中 | 核心契约（peer 校验 / manifest / settings / 加载器 / 会话 V4）**零 diff、无新增持久化承认**，但**四处官方升级指南级变化**：①**schedule-bundle 退役**（Web 组合全挂载 `schedule`/`ui-schedule`、preset 声明时钟行与四工具、加载 profile 自动摘 bundle；顶层 `time-context` override 不再命中）②**子路径插件不再读 `<subpath>/package.json`**（locale meta + `<subpath>/icon`）③**runtime invariants 全家删除**（引用行加载失败、四发射器不再 rethrow `INVARIANT`）④**运行时解析刷新 + HMR 包配置过期**（install/enable 即时生效，覆盖安装仍 restart-required）；另 stats dock 条目 `stats` 拆 `activity`/`usage`；4 包新增 / 1 删 / 1 改名 |
| 0.2.1-alpha.1 → 0.2.1-alpha.2 | 🔴 高 | **指南级 breaking ×10**：子代理激活换代（`startActivation()`，删 `run_in_background`/`backgroundMode`，in-process-driver 退役）、session-title provider 三导出删除、**`BundleInfo` 新增必填 `official`/`availability`**（构造方/精确断言即编译失败）、`{{cwd}}` 变量与子代理 `cwd` 配置键删除（→ `ctx.workingDirectory`）、`webRuntime`→`webStartup` 且拒通配 host、SSH/PTC helper `launch` 换代（protocol 2）、`TerminalBlockLabels` 新增必需 `commandLine()`、tool presentation 拒 `both` 档、Python PTC 强制 sandbox、可选包显式 bundle 挂载（装包≠挂载，profile 禁自动 peer 安装）；核心契约面（peer 闸门 / settings / cordis / schemastery / loader / 会话 V4）**仍零 diff**；缝 **+4**（workingDirectory/worktrees/translator/cotTranslation）**0 删除**；持久化 5 条同版本加性承认；slot +2（`conversation.chat.flow`/`reasoning.body`，`chat.node` declaredBy 移位） |
| 0.2.1-alpha.2 → 0.2.1-alpha.3 | 🔴 高 | **指南级 breaking ×6**：JSONL 持久化改插件命名空间（无默认导出，直接构造/`instanceof` 失效）、JobId 换代（`<kind>-<short-uuid>`、删 `executionId`）、子代理 `persona`/`toolFilter` 拒绝（改 `agentPreset`/`allowedAgentPresets`）、`installBundle` 已装报 `already-installed`、凭据优先级反转（存储 > env；headless 禁存储）、非页面 Connection 默认 `interactions:'none'`；**旧槽名 `conversation.message.images` 改名进 chat 家族（注入静默失效）**；新缝 `ctx.remoteAccess`/`ctx.webApp`；CUA 双新包 + RBAC；**闸门/settings/cordis 零 diff**；会话 V4 +2 同版本承认 |
| 0.2.1-alpha.3 → 0.2.1-alpha.4 | 🔴 高 | **装载闸门换代（0.2.1 线分水岭）**：`engines.dsh` 存在即单独决定兼容性并**忽略 dsh peers**（`workspace:` 值被拒；非字符串=拒载）；`PluginCompatibility.peers`→`requirements`（`IncompatiblePlugin` 同步）；插件市场族进门（`ctx.pluginMarket` 缝 + `plugins.tab` 槽 + 5 新包）；跨宿主 release 的更新不自动应用；其余零断裂（无新承认、settings 不动） |
| 0.2.1-alpha.4 → 0.2.1-alpha.5 | 🟡 中 | 账号通知契约放宽（`AccountBonusNotification` 元数据可选未校验、`orderId` 任意串、空 `expiresAt`=永不过期、新增可选 `title`）；新槽 `conversation.input.model.label`；PTC 指令组合化（prompt 形状敏感者注意）；闸门/包结构/承认清单零变化 |
| 0.2.1-alpha.5 → 0.2.1-rc.1 | 🟢 低 | **纯版本 bump**（355 个 package.json 版本行），零代码面变化；唯一动作是把 `0.2.1-rc.1` 加进宿主矩阵重跑冒烟（精确枚举止于 alpha.5 的写法会漏 rc.1） |
| 0.2.1-rc.1 → 0.2.1-rc.2 | 🟢 低 | 零必做：两新包全走既有缝 provider（`ctx.web`+`web-deepseek-api`）/ 既有槽 occupant（`model.label`+1017 徽章）路径；闸门/settings/vendor/slot 结构/会话 V4 零 diff（探针 13 列全等）；同三元组故 `^0.2.1-alpha.1` 与枚举写法天然覆盖 rc.2；唯一自查：同挂 `conversation.input.model.label` 的插件与官方徽章遮蔽竞争；⚠ 后续实证补记：`ctx.web` search/fetch provider 钉选由构造期快照改 volatile config 实时读，接管型插件需改 `settings.mutate`（见 v0.2.1-rc.2/README 观察点 #5） |
| 0.2.1-rc.2 → 0.2.1-rc.3 | 🟡 中 | 核心契约（闸门/settings/vendor/缝/slot 结构删改/会话 V4）**零 diff**，但**官方升级指南 1 篇**：`startSession`/`openWorkspace`/`connectWorkspace` 从每次新建改为**按 preset 复用空白会话**（签名不变语义变）；slot **+3**（三域 `*.actions` More 行，0 删）；条目可见性让渡用户（钉选/隐藏/More）；DeepSeek API-key 路由模型目录改跟随官方 `/models`（新 additive volatile 键 ×2）；枚举式 engines.dsh/peer 清单需加 `0.2.1-rc.3` 行 |
| 0.2.1-rc.3 → 0.2.1-rc.4 | 🟢 低 | **纯修复车，契约面全零**（闸门/settings/vendor/缝/槽/docs 整目录零 diff，指南 0 篇，配对探针 14 列全等）；三处运行态行为变：①View 页签 tooltip 仅估算溢出才挂、More 按钮文案不再含当前视图名（**locale 键 `session.moreViewsCurrent` 删**）——DOM 探针文案锚需改；②MCP 未宣告 resources 的服务器列表**短路空页不触服务器**（消费形状不变）；③账号目录诊断 stdout→stderr（ACP stdout 与协议消息分道）；枚举式清单需加 `0.2.1-rc.4` 行，caret 免 |
| 0.2.1-rc.4 → 0.2.1-rc.5 | 🟡 中 | **契约精化车——唯一作者面向 breaking**：slot `conversation.chat.reasoning.body` 的 `ReasoningBodyOwnerProps` 新增必填 `rawText: string`，**`text` 语义反转**（原始输出→Chat 处理后展示文本）——把 `text` 当 raw 用（正则/字数/复制/二次翻译源）的自定义 renderer **静默漂移**，必须切 `rawText`；`ReasoningContentInput` 不再 `extends ReasoningBodyOwnerProps`（Factory 签名不变，但泛型约束断链）；官方 cot-translation 只改 JSDoc，代码 `props.text` 未动（展示文本消费方兼容）；**闸门/capability-seams/slot key 集合/settings 核心/vendor/持久化 零 diff**；官方指南 1 篇（`v0.2.1-rc.4/reasoning-body-props/`）；不注入 reasoning.body 的插件代码零改动；枚举式清单加 `0.2.1-rc.5` 行、caret `^0.2.1-alpha.1` 免动；commit 数浅克隆下不可考 |
| 0.2.1-rc.4 → 0.2.2-alpha.2 | 🔴 待析 | **0.2.2 换代段（动态登记，分析未做；与 0.2.1-rc.5 并行分叉，非直连）**：树级 7242 files +311k/−696k（commit 数浅克隆下不可考）；闸门零 diff（装载判据不变，未列 0.2.2 的枚举串在 a.2 宿主仍拒载）；新缝族 forge/liveshare/action-cards 等；≥26 新包；指南补挂 +39 篇；插件影响面待逐主题核，**跟进前勿盲补枚举** |
| 0.2.2-alpha.2 → 0.2.2-alpha.3 | 🟡 中 | **功能交付段，无兼容面换代**（闸门/slot/持久化/settings 核心零 diff）；**行为 breaking ×1**：`fs-observation-policy` 默认 disabled → write/edit 不再强制先 read、`apply_patch` 工具进门——依赖 `FS_NOT_OBSERVED` 拒绝逻辑的插件需自查；SDK 加宽（`onUserQuestion` 返 `SdkUserQuestionResult` 含 `{cancelled}`、`RunResult.finishReason`）；Schedule 公共类型面重写；cordis `EntryTree.write()` 删除→`commit(change)`；+3 新包；新缝 `ctx.sessionLogDeepSeek`；指南 +17 篇；commit 数浅克隆不可考 |
| 0.2.2-alpha.3 → 0.2.2-rc.1 | 🟢 低 | **纯版本 bump**（387 个 package.json 版本行，零代码面变化）；**`latest` 从 0.2.1-rc.5 切换至本版（0.2.2 线接掌稳定通道）**；唯一动作：枚举式清单加 `0.2.2-rc.1` 行，caret `^0.2.2-alpha.1` 免动；功能面与 alpha.3 完全相同 |
| 0.2.2-rc.1 → 0.2.2-rc.2 | 🔴 高 | **大重构车**（4645 files +160,844/−58,399）：**capability-seams 8 面重排**——`ctx.officeToPdf`→**`ctx.officeKit`**（core，扩 rendering+recalculation，包 `office-to-pdf`→`office-kit`）、新 **`ctx.mcpManager`**（core）、`ctx.deepseekAccount` seam→**service**（删 `deepseek-account-platform` + `api-account-controller`）、`agent-team` 从 `experimental/` 迁 `team/` 且**语义收缩**为 shared task DAG（peer inbox / continuable-child 被砍，`agent-team-profile` 删）、`ctx.web` provider 去 `web-search-exa`/`web-search-perplexity`、`ctx.terminals` 加 `terminal-panel` provider、`ctx.sandbox`/`sandboxPolicy` 消费者扩；**桌面 Host cookie 431 根因修复**（cookie 忽略端口 → `dsh-auth-*` 累积撞 `maxHeaderSize`；`removeLegacyHostCookies()` + welcome 直传）；包 **+6/−5**；`persistence-catalog` **+345**（`team/mode` 事件、finish 联合值加 `refusal`/`retry`、child 元数据 `label` 变可选、新对象 `{enabled}`）；tool-present 错误分类学（`ToolArgsError`/`ToolContextUnavailableError`/`FS_NOT_REGULAR_FILE`）；指南集中补挂 **47 篇**；**闸门/slot-catalog/SESSION_FORMAT_VERSION 零 diff** |
| 0.2.2-rc.2 → 0.2.2-rc.3 | 🟢 低 | **小补丁车**（515 files，实质 135 文件 +10,474/−289）：**唯一功能** = 新实验服务 `ctx.deepseekChatImport`（`packages/experimental/deepseek-chat-import`，owner-only，DeepSeek 网页版聊天导出 zip 逐会话导入为本机 Session；非 owner 抛 `deepseekChatImport/owner-only`）；`docs/capability-seams.md` **+4 行**、`persistence.md` **+19 行/份**；**闸门/slot-catalog/persistence-catalog/桌面 src/deliverables 全零 diff**；指南 **0 篇**；枚举式清单加 `0.2.2-rc.3` 行，caret 免动 |
| 0.2.2-rc.3 → 0.2.2-rc.4 | 🟡 中 | **单主题修复车**（395 files，实质 15 文件 +199/−49）：**唯一作者面向 breaking** = DeepSeek `stop_reason: "refusal"` 的错误码从 `MALFORMED_RESPONSE` 独立为 **`CONTENT_REFUSED`**——①`LLM_FAILURE_CODES` 新增该码（**无 `retryChoice`**，不进默认重试集）②拒答**先 yield 终态 usage 再 throw**（rc.3 前拒答轮**没有** usage 块 → 按 usage 累加计费的插件会开始统计到这一轮）③消息体带 `stop_details.explanation`；伴生 liveshare 隧道 worker 透传 `ELECTRON_RUN_AS_NODE`（Desktop 下 worker 否则当 GUI 启动被单实例锁杀）+ 测试时钟相对化 + 新增 `deepseek-content-refusal` 快照；**闸门/seams/persistence/slot/vendor/lock/桌面 全零 diff**；指南 +1 篇（`v0.2.2-rc.3/deepseek-refusal-code/`） |
| 0.2.2-rc.4 → 0.2.2-rc.5 | 🟡 中 | **搜索默认值换代车（0.2.2 线尾版）**（433 files，实质 53 文件 +537/−214）：**base 组合删掉 `searchProvider: deepseek-search-api`**，`dsh-web` 改为按模型路由自动裁决——`deepseek-official`/`deepseek-account` 路由 → **`deepseek-official`（Messages 服务端搜索，无按次费用、按模型 token 计费，追加 `web/deepseek-search-llm-request` 事件）**；其他路由与模型请求之外 → `deepseek-search-api`；已配 `searchProvider`/`DSH_WEB_SEARCH_PROVIDER` 时偏好完全不生效；`WebSearchRequest` 新增可选 **`llmProvider`**（`tool-web` 由 `session.requestContext().provider` 填充，`searchReady()` 同路由同选）；设置页 `providerLegacy` **8 语改名**（旧版→**服务端搜索**）+ 新 locale 键 `searchAutoHint` + AUTO 项成为默认选中且不渲染 provider 面板；Messages provider 的 `snippet` 改为**优先用条目自带**、缺失才回落 `cited_text`；**闸门/seams/persistence/slot/vendor/lock/桌面 全零 diff**，`capability-seams.md` 描述**未同步**（代码口径为准）；指南 +1 篇（`v0.2.2-rc.4/web-search-deepseek-model-default/`）；**网关部署坑**：Messages 搜索端点不跟随模型 base URL，升级后会把 key 发到官方端点直到改存 Base URL 或钉回 Search API |
| 0.2.2-rc.5 → 0.2.3-alpha.1 | 🔴 高 | **0.2.3 线开线·跨线重组车**（7260 files +302,202/−83,093，实质 6845 文件）：**engines.node 地板抬升**（`>=24.9.0`→`^24.22.3 \|\| >=26.13.1`，undici 2026-11 安全修复——CI/容器/源码检出钉版必须跟进，桌面打包与 SDK 捆绑运行时自带 24.22.3）；**包结构大重组 47 处**（新 `connector/` 域 9 包；experimental UI 包转正 `client/`+`extensions/`；`credentials`→`account` 迁址；删 `tool-working-directory`/`ui-settings-plugins`/`ui-settings-plugin-inventory`）；**slot +1 `conversation.chat.aside`**（slot-catalog 换 blob）；**capability-seams 重写 +89/−26**（新缝 `ctx.deepseekAuth`/`ctx.cliAccounts`/`ctx.connectorAccounts`/`ctx.cuaPrograms`/`ctx.sessionStatus`/`ctx.upstreamSkills`/`ctx.mcpAccounts`/`ctx.mcpClientHost`/`ctx.remoteConnection`/`ctx.connection.authentication`）；**persistence +473/−203**（新 `workspace-root/change`/`action-cards/decision` 事件；**user·system·developer message 与 inbox/spliced·title-llm-request 五类 event SHA 重算=载荷形状变化**）；base 组合 +`deepseek-auth`/`cli-account`/`upstream-skills`、−`tool-working-directory`；**闸门零 diff（blob `2e4ca5736a77` 跨线保持，装载判据不变）**、SESSION_FORMAT_VERSION 恒 4、LLM `error.ts` 零 diff（**但新增 `packages/skill/skill/src/error.ts`：`SkillError`+`SKILL_INVALID_DEFINITION`，技能 provider 抛错语义换代**）；**指南 145→200（+55，五个 v0.2.2-rc.* 目录）——这 55 篇是真正的作者面向断裂面清单**：Cordis 4.x 七项 API 换代（`ctx.root`→`ctx[Context.root]`、`Service.config`→`.metadata`、`resolveConfig`→`resolveIntercept` 等，`symbols.root` 0→3）、七个包子路径删除（`/brand`×5、`/presentation`、`/search`）、**客户端 CSS 类名 `_<local>_<hash>`→`<hash>_<local>` 与 `data-plugin-css`→`data-plugin`+`data-path`（4→0 / →53）**、**设置页 `settings.plugins.tab` 槽与两包删除（自带 tab 静默消失）**、**工具面换代**（删 `working_directory`/`create_worktree`、增 `exit_worktree`、`cordis_inspect` 合并、`list_agents` 返 `{capacity,agents}`、office 三 skill→一） |
| 0.2.3-alpha.1 → 0.2.3-alpha.2 | 🟢 低（插件）/ 🟡 中（自建 CI 与打包链） | **运行时统一车**（488 files，实质 75 文件）：`packages/` 实质仅 3 文件全为注释（Node supported-floor 口径统一）→ **插件契约零变化**；**但构建/发布工具实质变更**：桌面 lock Node 24.21.0→24.22.3、Electron 44.7.0→44.11.5（原生 addon 0.1.9→0.1.10）、Python SDK exe 的 Node 从自由档位改钉死 `primaryLock.nodeVersion`、`run-gates` 重闸从版本号推断改显式 `DSH_NODE_COMPAT_BUILD=1`、undici `^6/^7/^8` 三档钉安全版；+1 指南 `v0.2.3-alpha.1/node-24-22-3/`（**挂 alpha.1 目录、本车才落地**）；**npm `alpha` 接掌本版**（稳定通道仍 rc.5）；闸门/seams/persistence 与 a.1 同 blob；枚举式清单加 `0.2.3-alpha.2` 行，caret 免动 |
| 0.2.3-alpha.2 → 0.2.3-alpha.3 | 🔴 高 | **0.2.3 线首个功能大车（非 bump）**（6033 files +249458/−32204，排 package.json 后 5582 实质）：闸门 blob / locale / cordis-root / skill-seam / SESSION_FORMAT_VERSION(=4) / engines.node **零 diff 或值不变**；**断裂集中客户端**——①三包 `dsh-client-ui-{primitives,slots,dockkit}` 转 `immediately` 动态插件包（包根→`<pkg>/client`，包根降为 stub `apply(){}`，tsc 可过运行期崩）②**React 18→19**（不再支持 18，删 API 运行期抛错）③新错误码 `INVALID_TOOL_ARGUMENTS`（取代部分 MALFORMED_RESPONSE + 入默认重试）④内置 General Settings 行迁 group item 槽（slot +12/0）⑤seams +8/0、包 406→428（tool-executor→tool-registry、tool-office→tool-document）；指南 201→231（+30，全挂 v0.2.3-alpha.2/ 目录）；枚举加 alpha.3 行 |
| 0.2.3-alpha.3 → 0.2.3-alpha.4 | 🔴 高（碰 Session 层/Remote/槽的插件）/ 🟡 中（只走 `ctx.agents.*` 的应用层） | **Session 数据层拆包车 + Cordis 派发语义车**（737 commits / 4005 files / +141102 / −30538）：闸门 blob **11 tag 连续同一**、SESSION_FORMAT_VERSION 仍 4、engines.node 值不变；**断裂全在 API**——①`dsh-session` 不再是插件（纯库无 `apply`），改挂 **`dsh-session-store`**，`/surface`/`/fork`/`/locale/*.json` 子路径删；②Session 构造改 **`ctx.sessionData`**（新包 `session-data`+`session-data-persisted`），`Session.create`/`fromRestore`、`SessionStore.create|prepare|fork` 与四 Options 类型删、`foldRequestHeader` 删；③空 `seed: []` 不再写 `session/end-seed`（seq −1）；④`ctx.emit()` 聚合成 `AggregateError`、派发中移除的监听器跳过；⑤slot +2/−1（删 `conversation.session.panel.indicator`）、chat node `usePresentation` 由槽 props 供、`PresentationInjected` 删；⑥`ToolExecution.parent`→`{token,environment}`；⑦Remote 重排（`models/*`、`desktopFiles/*`、feedback 只认活会话）；⑧seams +10/−1（删 `ctx.sessionFileReferences`）；⑨pi-ai 1.8 / 环境协议 1.0 / PTC state-loss；包 428→444（+16/−0）；指南 231→255（+24，挂 v0.2.3-alpha.3/ 目录）；枚举加 alpha.3/alpha.4 两行 |
| 0.2.3-alpha.4 → 0.3.0-alpha.1 | 🔴 高（碰执行宿主/Session state/Agent 创建/client 活动面的）/ 🟡 中（只走公开 `ctx.*` 与公开 slot 的） | **执行宿主改名车 + Session 状态层上移车**（744 commits / 3763 files / +156644 / −34699，**跨 minor 开线**）：闸门 blob **12 tag 连续同一**、SESSION_FORMAT_VERSION 仍 4、engines.node 值不变；**断裂全在命名空间归属**——①**`environment*`→`exec-host*` 全族改名**（包名/插件 id/`ctx.execHosts`/`execHostOption`/`toolExecHosts`/`exec-hosts/change`/`EXEC_HOST_*`+`HOST_*` 错误码/`HostUnsupportedError`/`ToolDefinition.host`/`exec.host`/`ctx.tools.setHosts`/`data.host`/`workingDirectoryHost`+`toolExecHost`/daemon `~/.cache/dsh/daemon/daemon-1.js`）；②**Session State Map 迁入 `ctx.sessionData`**（`register` 取代 `evaluateState`，投影 checkpoint 六方法 + `ProjectionCheckpoint*` 删，`SESSION_STATE_UNREGISTERED` 新码，registry 无 `sessionData` 提供者不激活）；③**Agent 创建改 `ctx.agents`**，`CONFIGURED_AGENT_IDENTITIES_KEY` 删，**`agent-loop` 的 `agents` 配置删（残留即校验失败）**；④**`ctx.sessionActivities`→`ctx.sessionPanelActivities`**，三个 client 包删内部 prop/快照类型再导出；⑤投影**停摆单元不再抛**（改读 `snapshot.error`/`meta[key].error`）、发布**一批一帧**且 `seq` 是 watermark；⑥`cachedPredecessorTitle` 删 → `getProjectionsFromCache(header, keys, { acceptLowerFormatVersion })`；⑦`ArraySessionData` 构造需第二参数 `service`；⑧slot **+5/−0**；seams **+6/−3**；⑨`SessionOrigin` 加 `'rewind'`、`workspace-root/change` 加 `host?`、`user/message` 加 `latest-reminder` → **7 个 persistence SHA 换值**；⑩pi-ai 1.9（22 删/55 增）、PTC 协议 6、app-cast 15fps、Forge `'tool-missing'`+`ForgeViewerQuery` 三必填；包 435→445（+18/−8）；指南 255→277（+22，挂 v0.2.3-alpha.4/ 目录）；**枚举上界 `<0.3.0-0` 已不覆盖本车** |

## 推荐阅读路径

### 按版本递进（推荐）

1. **v0.1.0-rc.5** — 架构基础（12 篇模块详解）
2. **v0.1.2-rc.1** — 第一次大重构（Breaking Changes 最多）
3. **v0.1.5-alpha.1** — 第二次大重构（Sidebar + Session V3）
4. **v0.1.6-alpha.1** — 第三次扩张（能力族矩阵 + 默认值收敛 + 启动代际化）
5. **v0.1.7-rc.1** — 第四次（**契约换代**：设置 + 插件清单 + 会话格式同时换挡）
6. **v0.2.0-rc.1** — 第五次（**世代门槛 + 组合裁剪**：peer 范围挡住跨线安装、Schedule 转 opt-in、遥测收口共享服务）
7. **v0.2.0-rc.2** — rc.1 的增量打磨（**计时提问 two-settlements**、桌面 CLI 自管理、ACL 单次修复；契约面零变化）
8. **v0.2.1-alpha.1** — 第六次（**挂载制与显示面收缩**：Schedule bundle 退役改 preset 贡献制、subpath 显示换代、invariants 退场、插件运行时解析"活"过来 + Claude Code mods 新能力族进门）
9. **v0.2.1-alpha.2** — 第七次（**编排 API 与 provider 面换代**：子代理激活统一化、session-title provider 换代、`BundleInfo` 必填字段、`{{cwd}}` 退场换 `ctx.workingDirectory` 新缝、Web 信任面 `webStartup` 换代；核心契约闸门面仍零 diff；指南级 breaking ×10 / 官方指南 20 篇）
10. **v0.2.1-alpha.3** — 第八次（**消费面契约换代**：JSONL 插件命名空间、JobId 身份、子代理 preset 组装、RBAC/CUA 两大能力族进门；闸门仍零 diff）
11. **v0.2.1-alpha.4** — 第九次（**装载闸门换代**：`engines.dsh` 独裁 + `requirements` 改名；插件市场进门——0.2.1 线的兼容性判定分水岭）
12. **v0.2.1-alpha.5 → v0.2.1-rc.2** — 收口段（通知契约放宽；rc.1 纯 bump，功能面即 a.5；rc.2 = 两小功能包进门零断裂）
13. **v0.2.1-rc.3** — 导航条目自定义车（三域 pins/隐藏/More + slot×3；**New Session 空白复用带官方指南 1 篇——本段唯一语义级行为变化**；DeepSeek 模型跟官方 /models）
14. **v0.2.1-rc.4** — 纯修复车（契约面全零；页签 tooltip 精化 + ACP stdout 保留给协议消息×2；只伤 DOM 探针文案锚与 stdout 日志抓取面）
15. **v0.2.1-rc.5** — 契约精化车（0.2.1 线现尾版；**reasoning body slot 换代**——`rawText` 新增 + `text` 语义反转 + `ReasoningContentInput` 脱钩；注入 body slot 且把 `text` 当 raw 用的插件必须切；其余面全零）
16. **v0.2.2-alpha.2 → rc.1** — 0.2.2 线（换代大段 + 功能交付 + 纯 bump 接掌 latest；闸门/slot/持久化零 diff；`fs-observation-policy` 默认关为唯一行为 breaking；SDK命令系统 + Schedule重写 + cordis loader换代；待全量缝隙分析后裁定跟进策略）
17. **v0.2.2-rc.2** — 0.2.2 线第一次大重构（**seams 8 面重排**：officeKit/mcpManager/deepseekAccount service 化/agent-team 迁家且语义收缩/去 exa·perplexity；桌面 cookie 431 根因修复；包 +6/−5；指南 47 篇）
18. **v0.2.2-rc.3 → rc.4 → rc.5** — 收口三连：rc.3 单功能（`deepseekChatImport`）→ rc.4 单错误码（**`CONTENT_REFUSED`**，且拒答轮开始产出 usage 块）→ rc.5 默认值翻转（**DeepSeek 模型会话的搜索改走 Messages 服务端搜索**，`WebSearchRequest` 加 `llmProvider`，设置页文案 8 语改名）

### 按角色

| 角色 | 推荐路径 |
|------|----------|
| **新插件开发者** | rc.5 架构总览 → 0.1.2 CHANGELOG → 0.1.5 CHANGELOG → 0.1.6 CHANGELOG → **0.1.7 CHANGELOG + 0.1.7 迁移指南** → 0.2.0 迁移指南（peer 范围）→ 0.2.1 的显示资源规则（locale meta + `<subpath>/icon`）与 `tool-schedule` preset 作用域范例 |
| **已有插件迁移** | 对应版本 CHANGELOG 的"插件迁移指南"小节；**跨两版者先读 [0.1.7-rc.1/diff-vs-0.1.5-rc.2.md](v0.1.7-rc.1/diff-vs-0.1.5-rc.2.md)**；0.1.7 → 0.2.0 只需 [0.2.0-rc.1/plugin-migration-guide.md](v0.2.0-rc.1/plugin-migration-guide.md)；0.2.0-rc.1/rc.2 → 0.2.1-alpha.1 需过一遍 [0.2.1-alpha.1/plugin-migration-guide.md](v0.2.1-alpha.1/plugin-migration-guide.md)（多数零修改；subpath 分发 / invariant 引用 / schedule bundle 用户有必做项） |
| **架构研究者** | rc.5 全部 14 篇 → dsh-015-notes.md → 0.1.6 的 `14-post-tag-master.md` → **0.1.7 的 `09-plugin-system.md`（插件体系全链）+ `06-memory.md`（V4 持久化）** → 0.2.0 的 `diff-vs-0.1.7-rc.2.md`（共享 OTel 服务 + ToolCallRecovery）→ 0.2.0-rc.2 的 `diff-vs-0.2.0-rc.1.md`（计时提问 two-settlements）→ 0.2.1 的 `diff-vs-0.2.0-rc.2.md`（Schedule 挂载制三代演变 + 运行时解析刷新 + mods 桥映射表） |
| **运维/部署** | **0.1.7 的 `CHANGELOG.md` §八「升级影响速查」+ `plugin-migration-guide.md` §九「升级检查清单」**；0.2.0 另需注意 **OTLP 端点迁移**（`harness-telemetry` → `dsh-otel-collector`）；0.2.1-alpha.1 注意：schedule-bundle 自动摘除后**手工删除顶层 `time-context` override**、桌面默认 **OS 分配端口**、公网部署需显式 **public URL**、Node 无 type-stripping 拒绝启动 |

## v0.1.0-rc.5 详细目录

| # | 文件 | 主题 | 核心概念 |
|---|------|------|----------|
| 01 | [01-vendor-cordis.md](v0.1.0-rc.5/01-vendor-cordis.md) | Cordis 框架层 | Service、Context、生命周期 |
| 02 | [02-core-product.md](v0.1.0-rc.5/02-core-product.md) | Core 产品主干 | 产品架构、核心流程 |
| 03 | [03-shell-capabilities.md](v0.1.0-rc.5/03-shell-capabilities.md) | Shell 能力缝 | shell 与 core 的衔接 |
| 04 | [04-llm-typer.md](v0.1.0-rc.5/04-llm-typer.md) | LLM 与 Typer | LLM 集成、类型系统 |
| 05 | [05-execution-world.md](v0.1.0-rc.5/05-execution-world.md) | 执行世界 | 会话管理、执行环境 |
| 06 | [06-memory.md](v0.1.0-rc.5/06-memory.md) | 记忆系统 | 记忆存储、检索、L1-L3 架构 |
| 07 | [07-multi-agent.md](v0.1.0-rc.5/07-multi-agent.md) | 多智能体 | AgentTeams、子代理、协作 |
| 08 | [08-human-agent-governance.md](v0.1.0-rc.5/08-human-agent-governance.md) | 人机协作与治理 | 治理框架、安全机制 |
| 09 | [09-cli-boot.md](v0.1.0-rc.5/09-cli-boot.md) | CLI 与 Boot | 命令行接口、启动流程 |
| 10 | [10-gui-frontend-backend.md](v0.1.0-rc.5/10-gui-frontend-backend.md) | GUI 前后端 | Web UI 架构、前后端通信 |
| 11 | [11-protocol-sdk.md](v0.1.0-rc.5/11-protocol-sdk.md) | 协议与 SDK | 通信协议、SDK 设计 |
| 12 | [12-engineering.md](v0.1.0-rc.5/12-engineering.md) | 工程体系 | 构建、测试、发布 |
| — | [architecture-overview.md](v0.1.0-rc.5/architecture-overview.md) | 架构总览 | 全局架构图、模块关系 |
| — | [module-template.md](v0.1.0-rc.5/module-template.md) | 模块详解模板 | 文章编写规范 |

## v0.1.5-rc.2 详细目录

| # | 文件 | 主题 | 核心概念 |
|---|------|------|----------|
| 01 | [01-cordis-framework.md](v0.1.5-rc.2/01-cordis-framework.md) | Cordis 框架层 | Service、Context、生命周期 |
| 02 | [02-core-product.md](v0.1.5-rc.2/02-core-product.md) | Core 产品主干 | 产品架构、核心流程 |
| 03 | [03-shell-capabilities.md](v0.1.5-rc.2/03-shell-capabilities.md) | Shell 能力缝 | shell 与 core 的衔接 |
| 04 | [04-llm-typer.md](v0.1.5-rc.2/04-llm-typer.md) | LLM 与 Typer | LLM 集成、类型系统 |
| 05 | [05-execution-world.md](v0.1.5-rc.2/05-execution-world.md) | 执行世界 | fs/sandbox/code-runtime |
| 06 | [06-memory.md](v0.1.5-rc.2/06-memory.md) | 记忆系统 | Session V3、compaction |
| 07 | [07-multi-agent.md](v0.1.5-rc.2/07-multi-agent.md) | 多智能体 | 子代理目录、模型路由 |
| 08 | [08-human-agent-governance.md](v0.1.5-rc.2/08-human-agent-governance.md) | 人机协作与治理 | 治理框架、安全机制 |
| 10 | [10-gui-frontend-backend.md](v0.1.5-rc.2/10-gui-frontend-backend.md) | GUI 前后端 | Web UI、Sidebar 重写 |
| 11 | [11-protocol-sdk.md](v0.1.5-rc.2/11-protocol-sdk.md) | 协议与 SDK | SDK、ACP、MCP |
| 12 | [12-engineering.md](v0.1.5-rc.2/12-engineering.md) | 工程体系 | 构建、测试、发布 |
| — | [plugin-migration-guide.md](v0.1.5-rc.2/plugin-migration-guide.md) | **插件迁移深度指南** | **Token/Permission/Inbox/Adapter 全面迁移** |
| — | [architecture-overview.md](v0.1.5-rc.2/architecture-overview.md) | 架构总览 | 全局架构图、模块关系 |
| — | [changelog-alpha1-rc1.md](v0.1.5-rc.1/changelog-alpha1-rc1.md) | Alpha.1→RC.1 变更 | 反馈对话框、产物卡片 |
| — | [changelog-rc1-rc2.md](v0.1.5-rc.2/changelog-rc1-rc2.md) | RC.1→RC.2 变更 | 反馈对称化、UI 精化 |

## v0.1.6-alpha.1 详细目录

> 快照基准：tag `dsh-v0.1.6-alpha.1` (`0a15e36e7f`)，对比上版 `dsh-v0.1.5-rc.2` (`fb2c4b9e69`)，800 commits。

| # | 文件 | 主题 | 本版核心 |
|---|------|------|----------|
| 01 | [01-cordis-framework.md](v0.1.6-alpha.1/01-cordis-framework.md) | Cordis 框架层 / 启动 | profile 解析不可变代际、启动失败分级、原生缓存归 addon |
| 02 | [02-core-product.md](v0.1.6-alpha.1/02-core-product.md) | Core 产品主干 | `agent/created` 改 serial、会话历史同步读取废弃、`ctx.ptcRuntime` 更名 |
| 03 | [03-shell-capabilities.md](v0.1.6-alpha.1/03-shell-capabilities.md) | Shell / 子进程 / 终端 | **新增 `packages/ssh`**、子进程双工控制管道、侧栏终端 |
| 04 | [04-llm-typer.md](v0.1.6-alpha.1/04-llm-typer.md) | LLM 能力族与 Typert | **DeepSeek 默认 Messages**、V41 目录、图片 token 网格投影 |
| 05 | [05-execution-world.md](v0.1.6-alpha.1/05-execution-world.md) | 执行世界 | **`code-runtime` → `ptc-runtime`**、受限 Node 执行、沙箱取消语义 |
| 06 | [06-memory.md](v0.1.6-alpha.1/06-memory.md) | 记忆与会话落地 | **持久化类型变更档案体系**、`compaction-image-offload`、图片卸载事件 |
| 07 | [07-multi-agent.md](v0.1.6-alpha.1/07-multi-agent.md) | 多智能体 | `ralph` 默认关闭、workflow 复用 PTC 沙箱、子代理创建语义 |
| 08 | [08-human-agent-governance.md](v0.1.6-alpha.1/08-human-agent-governance.md) | 人机协作与治理 | 命令身份拆分、权限修复、预设门控 |
| 10 | [10-gui-frontend-backend.md](v0.1.6-alpha.1/10-gui-frontend-backend.md) | GUI 前后端与桌面端 | 侧栏终端、置顶折叠头、Mermaid 全屏、归档会话恢复、`RemoteMock` |
| 11 | [11-protocol-sdk.md](v0.1.6-alpha.1/11-protocol-sdk.md) | 协议与 SDK | **MCP 官方 SDK 协商 + resources/instructions**、headless 机器可读运行面 |
| 12 | [12-engineering.md](v0.1.6-alpha.1/12-engineering.md) | 工程体系与发布 | 实验包公开发布与默认隔离闸门、持久化档案文档体系 |
| 13 | [13-browser-and-computer-use.md](v0.1.6-alpha.1/13-browser-and-computer-use.md) | **浏览器与桌面交互（新能力族）** | `ctx.browserUse` / `ctx.computerUse` 独占具名注册 |
| — | [CHANGELOG.md](v0.1.6-alpha.1/CHANGELOG.md) | **本版变更要点** | 4 新能力族 / 2 退役 / 3 默认值 / 契约变更 |
| — | [plugin-migration-guide.md](v0.1.6-alpha.1/plugin-migration-guide.md) | **插件迁移深度指南** | manifest、会话历史、解析代际、PTC 改名、E2B 退役、升级清单 |
| — | [architecture-overview.md](v0.1.6-alpha.1/architecture-overview.md) | 架构总览 | 52 组包结构、文件树、版本演进对比 |
| — | [14-post-tag-master.md](v0.1.6-alpha.1/14-post-tag-master.md) | **tag 之后的 master（未发布）** | `worktree-bootfast2` 启动提速波；快照漂移点 |

## v0.1.7-rc.1 详细目录

> 快照基准：tag `dsh-v0.1.7-rc.1` (`46a7f68b09`，2026-09-23)，对比上版 `dsh-v0.1.6-alpha.1` (`0a15e36e7f`)，**2504 commits（843 merge）｜6083 files ｜+475,425 / −133,742**。
> 顶层包组 52 → **54**；`package.json` 315 → **344**；`SESSION_FORMAT_VERSION` 3 → **4**。

| # | 文件 | 主题 | 本版核心 |
|---|------|------|----------|
| 01 | [01-cordis-framework.md](v0.1.7-rc.1/01-cordis-framework.md) | Cordis 框架层 / 启动 / profile | app-boot 拆包（新增 `dsh-hmr` / `dsh-config-editor` / `dsh-plugin-manager`）、解析后端改名（`ProfileResolutionGeneration` → `RuntimeResolution`）、profile 自有 live 配置、`--dump-config-schema` |
| 02 | [02-core-product.md](v0.1.7-rc.1/02-core-product.md) | Core 产品主干 | 一等 tool role 消息、生产者自有 source（core 内 5 处改写）、`developer/message` + `headerSeq` 全链校验、fork 放宽与 `forked`、`projectContent` + `deferLoading` |
| 03 | [03-shell-capabilities.md](v0.1.7-rc.1/03-shell-capabilities.md) | Shell / 子进程 / 终端 / SSH | **`run()` 与 `start()` 收敛为唯一 `execute()`**、前台超时提升为后台 job、用户终端权限模型、持久 pwsh 受控提示符、终端活动观察缝 |
| 04 | [04-llm-typer.md](v0.1.7-rc.1/04-llm-typer.md) | LLM 能力族与 Typert | **DeepSeek 彻底 Messages-only**（protocols 目录消失、`protocol` 键抛错）、`inputModalities` 与运行时图像能力闸门、Remote 双向流类型、凭证新包 |
| 05 | [05-execution-world.md](v0.1.7-rc.1/05-execution-world.md) | 执行世界与隔离 | **Windows ACL 强制完整性隔离**、sandbox same-mode、jobs 缝大规模收敛、spill 改 token 预算（`maxInlineBytes` → `maxInlineTokens`）、`fs.watch` 新能力 |
| 06 | [06-memory.md](v0.1.7-rc.1/06-memory.md) | 会话落地与记忆 | **V4 打开即自动迁移**（读 open 内存 `prepared`、写 open 发布后继）、native V4 关系校验（新增 `relationships.ts`）、projection cache 双重身份、compaction 预算化 |
| 07 | [07-multi-agent.md](v0.1.7-rc.1/07-multi-agent.md) | 多智能体 | Agent Teams 单一 bundle（**删除 `agent-team-web-profile`，非改名**）、子代理目录改父目录直读、可续期容量（默认 8 / 深度 1，不排队）、workflow 后台运行 |
| 08 | [08-human-agent-governance.md](v0.1.7-rc.1/08-human-agent-governance.md) | 人机协作与治理 | settings 服务整体重写（`SettingsProvider` → `SettingsForms`，`settings-file` 整包删除）、权限默认值迁回 Config、`user-questions` 加 `callId`、6 个治理插件统一 `MessageSourceMap` |
| 09 | [09-plugin-system.md](v0.1.7-rc.1/09-plugin-system.md) | **插件体系（全链）** | **整套插件管理本区间从零落地**（引导式安装状态机、安装源注册表、7 个席位、4 个伴随包）、**`engines.dsh` 无运行时读取方**、`peerDependencies` 强制校验、`patchReload` 删除 |
| 10 | [10-gui-frontend-backend.md](v0.1.7-rc.1/10-gui-frontend-backend.md) | GUI 与桌面端 | `packages/client` 53 → **59** 包、会话行菜单**扩展席位 API**、`client-modules` rev 改 mtime/ctime/size、`readBytes` 改 `Uint8Array`、桌面九项（强制更新 / NSIS / caption / vibrancy / webview / 崩溃报告） |
| 11 | [11-protocol-sdk.md](v0.1.7-rc.1/11-protocol-sdk.md) | 协议、远端与 SDK | **远端双工流**（`item`/`end` 帧、`streamInboxBytes` 默认 262144、`gateway/uplink-overflow`）、宿主独占远端输入校验、二进制工作区传输、路由门 `verify-client-route-resolution` |
| 12 | [12-engineering.md](v0.1.7-rc.1/12-engineering.md) | 工程体系、持久化评审与遥测 | 文档即契约（英文 md 167 → 176、三语 blob 哈希）、`persistence-review.ts` + inventory format 2 + `finalized/v4.json`、`no-unknown-casts` 基线 561 条目、五条新增静态门 |
| 13 | [13-browser-computer-and-voice.md](v0.1.7-rc.1/13-browser-computer-and-voice.md) | 浏览器 · 桌面操作 · 语音 | **语音输入族 5 包（全新，SenseVoice）**、`ctx.speechToText` / `ctx.speechController`、无人值守浏览器与终端回收、桌面浏览器 webview |
| 14 | [14-deliverables-document-office.md](v0.1.7-rc.1/14-deliverables-document-office.md) | 交付物与 Office 文档栈 | `deliverables` 与 `document` 两个**新顶层包组**；**`tool-present` 是搬家不是新写**（digest 未变）、真正新增是 `workspace-changes`、Office「每平台一个引擎」 |
| — | [CHANGELOG.md](v0.1.7-rc.1/CHANGELOG.md) | **本版变更要点** | 26 项变更总表 + 8 大节详解（持久化 / 插件契约 / 设置 / 新能力族 / GUI / 文档 / 工程 / 升级速查） |
| — | [plugin-migration-guide.md](v0.1.7-rc.1/plugin-migration-guide.md) | **插件迁移深度指南** | 6 项破坏性变更的证据链、迁移动作表、10 步检查清单、可复核命令 |
| — | [diff-vs-0.1.5-rc.2.md](v0.1.7-rc.1/diff-vs-0.1.5-rc.2.md) | **跨两版累积差异（0.1.5-rc.2 → 0.1.7-rc.1）** | 3304 commits 累积视角；6 张三版对照表（清单 / 设置 / 会话 / 启动 / 客户端 / 执行世界）；13 项破坏性变更按优先级排序 |
| — | [architecture-overview.md](v0.1.7-rc.1/architecture-overview.md) | 架构总览 | 54 组包结构、分层图、治理体系、版本演进三版对比、下钻路线图 |

> **本版有三个"反直觉"结论必须记住**：
> 1. **兼容性校验读 `peerDependencies`，不是 `engines.dsh`**（后者至今无运行时读取方）；
> 2. **`tool-present` 不是本版新写的**（仅从 `packages/fs` 搬家，持久化 digest 未变）；
> 3. **`agent-team-web-profile` 是整包删除而非改名**（0.1.6 时两包并存），会留下"既有 profile 启动即失败"的缺口。

## v0.1.7-rc.2 详细目录

> 快照基准：tag `dsh-v0.1.7-rc.2` (`477b4f4205`，2026-09-24)，对比上版 `dsh-v0.1.7-rc.1` (`46a7f68b09`)，335 commits（224 非 merge + 111 merge）。
> 模块级系统性结构与 rc.1 一致，14 篇编号文档沿用 rc.1 全量分析（各篇顶部"基线说明"）。

| 文件 | 主题 |
|-----|------|
| [README.md](v0.1.7-rc.2/README.md) | 更新要点（一句话总结 + 版本序列定位 + 变更分组 + Breaking Changes） |
| [CHANGELOG.md](v0.1.7-rc.2/CHANGELOG.md) | 逐提交分组（Features / Fixes / Reverted） |
| [diff-vs-0.1.7-rc.1.md](v0.1.7-rc.2/diff-vs-0.1.7-rc.1.md) | 文件热度 + 逐主题 diff（动态工具更新、providers 拆分、快捷键） |
| [plugin-migration-guide.md](v0.1.7-rc.2/plugin-migration-guide.md) | 插件迁移（结论：无迁移项） |
| [architecture-overview.md](v0.1.7-rc.2/architecture-overview.md) | 架构总览（rc.1 基线沿用） |

## v0.2.0-rc.1 详细目录

> 快照基准：tag `dsh-v0.2.0-rc.1` (`4878cdabd8`，2026-09-28)，对比上版 `dsh-v0.1.7-rc.2` (`477b4f4205`)，261 commits（167 非 merge + 94 merge）。
> 表面统计 +20374/−77957，其中 −75173 来自 `docs/persistence-schema.json` 压缩（非代码）。
> 新增 4 包（`telemetry/otel`、`client/product-analytics`、`client/ui-settings-session-log`、`experimental/schedule-bundle`），无删除无改名；`SESSION_FORMAT_VERSION` 保持 4；模块级 14 篇基线沿用。

| 文件 | 主题 |
|-----|------|
| [README.md](v0.2.0-rc.1/README.md) | 更新要点（Schedule opt-in、OTel 收口、productAnalytics、peer 世代门槛） |
| [CHANGELOG.md](v0.2.0-rc.1/CHANGELOG.md) | 逐提交分组（含 Behavior Changes 与 Reverted 专节） |
| [diff-vs-0.1.7-rc.2.md](v0.2.0-rc.1/diff-vs-0.1.7-rc.2.md) | 文件热度 + 9 个主题逐 diff + 复核命令 |
| [plugin-migration-guide.md](v0.2.0-rc.1/plugin-migration-guide.md) | **peer 范围世代门槛**（🔴 唯一必做）、Schedule 复核、`displayTitle` 空串、9 步检查清单 |
| 01–14 编号文档 + [architecture-overview.md](v0.2.0-rc.1/architecture-overview.md) | 模块基线（0.1.7-rc.1 全量分析沿用，各篇"基线说明"已注明） |

## v0.2.0-rc.2 详细目录

> 快照基准：tag `dsh-v0.2.0-rc.2` (`639ed01539`，2026-09-29)，对比上版 `dsh-v0.2.0-rc.1` (`4878cdabd8`)，187 commits（140 非 merge + 47 merge）。
> 1022 files changed, +33253/−6141；无新增/删除/改名包；`SESSION_FORMAT_VERSION` 保持 4；peer 校验 / manifest / settings 零 diff。
> 本目录**不含**编号模块文档——rc.2 没有触及任何模块的结构性结论，14 篇基线沿用 v0.2.0-rc.1。

| 文件 | 主题 |
|-----|------|
| [README.md](v0.2.0-rc.2/README.md) | 更新要点（计时提问 two-settlements、桌面 CLI 管理、ACL 单次修复、模型选择器、性能） |
| [CHANGELOG.md](v0.2.0-rc.2/CHANGELOG.md) | 逐提交分组（含 Behavior Changes 与 🔌 插件可见标记） |
| [diff-vs-0.2.0-rc.1.md](v0.2.0-rc.2/diff-vs-0.2.0-rc.1.md) | 文件热度 + 12 个主题逐 diff + 插件可见面核对 + 复核命令 |
| [plugin-migration-guide.md](v0.2.0-rc.2/plugin-migration-guide.md) | 结论：**rc.1 清单照做即可，rc.2 无新增必做项**；timed 模式 / 问题卡契约增量 / 文案适配观察点 |

## v0.2.1-alpha.1 详细目录

> 快照基准：tag `dsh-v0.2.1-alpha.1` (`5badb15009`，2026-10-03)，对比上版 `dsh-v0.2.0-rc.2` (`639ed01539`)，266 commits（201 非 merge + 65 merge）。
> 4190 files changed, +51032/−32761；**4 包新增 / 1 删除 / 1 改名**；`SESSION_FORMAT_VERSION` 保持 4；peer 校验 / manifest schema / settings 核心 / 加载器零 diff；无新增持久化承认。
> 本目录**不含**编号模块文档——14 篇基线沿用 v0.2.0-rc.1；官方升级指南 4 篇（`docs/upgrade-guide/v0.2.0-rc.2/`）是本版必做项的权威源。

| 文件 | 主题 |
|-----|------|
| [README.md](v0.2.1-alpha.1/README.md) | 更新要点（Schedule 换挂载制、mods 桥、运行时解析刷新、invariants 退场、subpath 显示换代） |
| [CHANGELOG.md](v0.2.1-alpha.1/CHANGELOG.md) | 逐提交分组（含 Packages 结构变化与 📋 官方指南标记） |
| [diff-vs-0.2.0-rc.2.md](v0.2.1-alpha.1/diff-vs-0.2.0-rc.2.md) | 13 个变更族逐 diff + 提交号链 + 复核命令 |
| [plugin-migration-guide.md](v0.2.1-alpha.1/plugin-migration-guide.md) | 三类必做项（subpath 显示迁移 / invariants 清理 / schedule bundle 收尾）+ rc.1 条目状态表 + 检查清单 |

## v0.2.1-alpha.3 / alpha.4 / alpha.5 / rc.1 / rc.2 / rc.3 / rc.4 / rc.5 详细目录

> 快照基准：`dsh-v0.2.1-alpha.3`（`2fbf4359b8`，2026-10-14）→ `dsh-v0.2.1-alpha.4`（`86a402200d`，2026-10-15）→ `dsh-v0.2.1-alpha.5`（`1517a4dbca`，2026-10-16）→ `dsh-v0.2.1-rc.1`（`1600d8a1e1`，2026-10-16）→ `dsh-v0.2.1-rc.2`（`687f282e86`，2026-10-17）→ `dsh-v0.2.1-rc.3`（`1f81c047fc`，2026-10-23）→ `dsh-v0.2.1-rc.4`（`504a01a957`，2026-10-26）→ `dsh-v0.2.1-rc.5`（`b830ec950f`，2026-10-29，PR #7572）；相邻 tag 间无中间 tag。rc.4/rc.5 **≠ master tip**（origin/master 现为 `f3803c9697`，即 0.2.2-alpha.2），rc.5 是 0.2.1 release branch 的补丁车。各目录均为四件套（不含编号模块文档，14 篇基线沿用 v0.2.0-rc.1）。
| 目录 | 文件 | 主题 |
|---|---|---|
| `v0.2.1-alpha.3/` | [README](v0.2.1-alpha.3/README.md) · [CHANGELOG](v0.2.1-alpha.3/CHANGELOG.md) · [diff-vs-0.2.1-alpha.2](v0.2.1-alpha.3/diff-vs-0.2.1-alpha.2.md) · [migration](v0.2.1-alpha.3/plugin-migration-guide.md) | RBAC/CUA 进门；JSONL/JobId/子代理 preset/槽名四类换代；14 篇指南 |
| `v0.2.1-alpha.4/` | [README](v0.2.1-alpha.4/README.md) · [CHANGELOG](v0.2.1-alpha.4/CHANGELOG.md) · [diff-vs-0.2.1-alpha.3](v0.2.1-alpha.4/diff-vs-0.2.1-alpha.3.md) · [migration](v0.2.1-alpha.4/plugin-migration-guide.md) | **闸门换代 `engines.dsh` 独裁 + `requirements` 改名**；插件市场族；闸门双时代对照表 |
| `v0.2.1-alpha.5/` | [README](v0.2.1-alpha.5/README.md) · [CHANGELOG](v0.2.1-alpha.5/CHANGELOG.md) · [diff-vs-0.2.1-alpha.4](v0.2.1-alpha.5/diff-vs-0.2.1-alpha.4.md) · [migration](v0.2.1-alpha.5/plugin-migration-guide.md) | 账号通知契约放宽；model.label 槽；PTC 指令组合化 |
| `v0.2.1-rc.1/` | [README](v0.2.1-rc.1/README.md) · [CHANGELOG](v0.2.1-rc.1/CHANGELOG.md) · [diff-vs-0.2.1-alpha.5](v0.2.1-rc.1/diff-vs-0.2.1-alpha.5.md) · [migration](v0.2.1-rc.1/plugin-migration-guide.md) | 纯 bump；含 **0.2.0-rc.2 → 0.2.1-rc.1 全程缝隙总账** |
| `v0.2.1-rc.2/` | [README](v0.2.1-rc.2/README.md) · [CHANGELOG](v0.2.1-rc.2/CHANGELOG.md) · [diff-vs-0.2.1-rc.1](v0.2.1-rc.2/diff-vs-0.2.1-rc.1.md) · [migration](v0.2.1-rc.2/plugin-migration-guide.md) | DeepSeek Search/Fetch API + 1017 徽章（model.label 槽首个官方 occupant）；契约面零断裂（provider 钉选 volatile 化见 README 观察点 #5） |
| `v0.2.1-rc.3/` | [README](v0.2.1-rc.3/README.md) · [CHANGELOG](v0.2.1-rc.3/CHANGELOG.md) · [diff-vs-0.2.1-rc.2](v0.2.1-rc.3/diff-vs-0.2.1-rc.2.md) · [migration](v0.2.1-rc.3/plugin-migration-guide.md) | 导航条目自定义（新包 ui-entry-customization；三域 pins/隐藏/More，slot +3）；**New Session 空白复用（官方指南 1 篇，签名不变语义变）**；DeepSeek 跟官方 /models listing |
| `v0.2.1-rc.4/` | [README](v0.2.1-rc.4/README.md) · [CHANGELOG](v0.2.1-rc.4/CHANGELOG.md) · [diff-vs-0.2.1-rc.3](v0.2.1-rc.4/diff-vs-0.2.1-rc.3.md) · [migration](v0.2.1-rc.4/plugin-migration-guide.md) | 纯修复车：页签 tooltip 估算溢出才挂 + More 文案静态化（locale 键 moreViewsCurrent 删）；ACP stdout 保留（账号诊断→stderr；MCP 未宣告 resources 列表短路）；**契约面/docs 整目录零 diff**，指南 0 篇 |
| `v0.2.1-rc.5/` | [README](v0.2.1-rc.5/README.md) · [CHANGELOG](v0.2.1-rc.5/CHANGELOG.md) · [diff-vs-0.2.1-rc.4](v0.2.1-rc.5/diff-vs-0.2.1-rc.4.md) · [migration](v0.2.1-rc.5/plugin-migration-guide.md) | **契约精化车（0.2.1 线现尾版）**：slot `conversation.chat.reasoning.body` 的 `ReasoningBodyOwnerProps` **新增必填 `rawText`** + **`text` 语义反转**（原始输出→展示文本）；`ReasoningContentInput` 脱钩；新增内部模块 `reasoning-text.ts`；闸门/seams/slot key 集合/vendor/持久化 零 diff；指南 1 篇（目录 `v0.2.1-rc.4/reasoning-body-props/`） |
| `v0.2.2-alpha.2/` | [README](v0.2.2-alpha.2/README.md) | 0.2.2 线首 tag（动态登记，四件套未做）：7242 files +311k/−696k；闸门零 diff；缝 +50；≥26 新包；指南补挂 +39 |
| `v0.2.2-alpha.3/` | [README](v0.2.2-alpha.3/README.md) | 0.2.2 线第二版（功能交付段）：2315 files；闸门/slot/持久化零 diff；**fs-observation-policy 默认关**；SDK命令系统/Schedule重写/cordis loader换代；指南 +17 篇 |
| `v0.2.2-rc.1/` | [README](v0.2.2-rc.1/README.md) | 纯 bump（2026-11-04～11-19 间为 `latest`，现由 rc.5 接替）：387 package.json 版本行，零代码面变化 |
| `v0.2.2-rc.2/` | [README](v0.2.2-rc.2/README.md) | 大重构车：桌面 Host cookie 431 根因修复（`removeLegacyHostCookies` + welcome 直传）；capability-seams 8 面重排（officeKit/mcpManager/deepseekAccount service 化/agent-team 迁家收缩/去 exa·perplexity）；包 +6/−5；persistence +345；指南 47 篇；闸门零 diff |
| `v0.2.2-rc.3/` | [README](v0.2.2-rc.3/README.md) | 小补丁车：新实验服务 `ctx.deepseekChatImport`（owner-only 聊天导出导入）；缝 +4 / persistence.md +19；其它面零 diff；指南 0 篇 |
| `v0.2.2-rc.4/` | [README](v0.2.2-rc.4/README.md) | 单主题修复车：**`CONTENT_REFUSED` 新错误码**（拒答不再报 `MALFORMED_RESPONSE`）+ 拒答前先 yield usage；liveshare worker 透传 `ELECTRON_RUN_AS_NODE`；实质 15 文件；闸门/seams/slot/vendor 全零；指南 1 篇 |
| `v0.2.2-rc.5/` | [README](v0.2.2-rc.5/README.md) | **搜索默认值换代车（0.2.2 线尾版）**：base 删 `searchProvider`，`dsh-web` 按模型路由自动选（DeepSeek 路由→Messages 服务端搜索；其余→Search API）；`WebSearchRequest` 加 `llmProvider`；设置页 8 语文案改名 + `searchAutoHint`；实质 53 文件；闸门/seams/slot/vendor 全零；指南 1 篇；**现 `latest`=`next`=本版（2026-11-19 上提）** |
| `v0.2.3-alpha.1/` | [README](v0.2.3-alpha.1/README.md) | **0.2.3 线开线·跨线重组车（线首版）**：7260 files；包结构 47 处重组（connector/ 新域 9 包、experimental UI 转正、credentials→account）；engines.node 地板抬升 `^24.22.3 \|\| >=26.13.1`；seams 重写（新 deepseekAuth/cliAccounts/connectorAccounts 等 10 缝）；persistence +473（五类 event SHA 重算）；闸门 blob 跨线保持；**指南 145→200（+55，五个 v0.2.2-rc.* 目录）——Cordis 4.x 七项 API 换代 / 客户端 CSS 类名换代 / 设置页 tab 与两包删除 / 工具面换代 / SkillError 均在此车落地** |
| `v0.2.3-alpha.2/` | [README](v0.2.3-alpha.2/README.md) | **运行时统一车**：实质 75 文件、packages 仅 3 文件注释跟进（插件契约零变化），**但构建/发布工具实质变更**（桌面 lock Node 24.22.3 / Electron 44.11.5 / Python SDK exe 钉死 / CI 闸改显式开关）；+1 指南 `node-24-22-3`（挂 alpha.1 目录、本车落地）；**npm `alpha` 接掌本版**；闸门/seams/persistence 同 a.1 |
| `v0.2.3-alpha.3/` | [README](v0.2.3-alpha.3/README.md) | **客户端换代车（0.2.3 线首个功能大车）**：6033 files、5582 实质（非 bump）；三包转 `immediately` 动态插件包（包根→`<pkg>/client`）+ React 18→19 + 新错误码 `INVALID_TOOL_ARGUMENTS` + General Settings 行迁 group item 槽（slot +12/0）+ seams +8/0 + 包 406→428（tool-executor→tool-registry、tool-office→tool-document）；闸门/持久化名/SESSION_FORMAT/engines.node 零 diff 或值不变；指南 201→231；落卡 VD-022-023-16~19 |
| `v0.2.3-alpha.4/` | [README](v0.2.3-alpha.4/README.md) | **Session 数据层拆包车 + Cordis 派发语义车**：737 commits / 4005 files / +141102/−30538；`dsh-session` 不再是插件（纯库无 `apply`）→ 改挂 `dsh-session-store`（`/surface` `/fork` `/locale/*.json` 子路径删）；Session 构造改 `ctx.sessionData`（`Session.create`/`fromRestore`、`SessionStore.create|prepare|fork`、四 Options 与 `foldRequestHeader` 全删）；空 `seed: []` 不再写 `session/end-seed`（seq −1）；`ctx.emit()` 聚合成 `AggregateError`、派发中移除的监听器跳过；slot +2/−1（删 `conversation.session.panel.indicator`）、chat node `usePresentation` 由槽 props 供（`PresentationInjected` 删）；`ToolExecution.parent`→`{token,environment}`；Remote 重排（`models/*`、`desktopFiles/*`、feedback 只认活会话）；seams +10/−1（删 `ctx.sessionFileReferences`）；pi-ai 1.8 / 环境协议 1.0 / PTC state-loss；包 428→444（+16/−0）；指南 231→255；**闸门 blob 11 tag 连续同一、SESSION_FORMAT_VERSION 仍 4、engines.node 值不变** |

## 原始来源

- 源码快照: `deepseek-harness/` 各 tag（本地已 fetch 至 **`dsh-v0.2.1-rc.5`**（`b830ec950f`，2026-10-29）、**`dsh-v0.2.2-alpha.2`**（`f3803c9697`，2026-10-27）、**`dsh-v0.2.2-alpha.3`**（`05b1cae8db`，2026-11-03）、**`dsh-v0.2.2-rc.1`**（`66491b05e3`，2026-11-04）、**`dsh-v0.2.2-rc.2`**（`ddac96760b`，2026-11-11）、**`dsh-v0.2.2-rc.3`**（`38a6a5c965`，2026-11-13）、**`dsh-v0.2.2-rc.4`**（`3f321d32bfe3`，2026-11-17）、**`dsh-v0.2.2-rc.5`**（`9c2670d3bce5`，2026-11-18，0.2.2 线尾）、**`dsh-v0.2.3-alpha.1`**（`d98f5d685192`，2026-11-22，0.2.3 线首车）、**`dsh-v0.2.3-alpha.2`**（`4b399c39a6d1`，2026-11-22）、**`dsh-v0.2.3-alpha.3`**（`841f76d3c5`，2026-11-28）、**`dsh-v0.2.3-alpha.4`**（`da0d9842537f`，2026-12-05，现 `alpha` 标），早期均为 depth=1 浅拉（2026-11-27 起基线仓已换完整克隆，见下）；对象库含 dsh-v0.2.1-alpha.1..rc.5 全 tag + dsh-v0.2.2-alpha.2/alpha.3/rc.1..rc.5 + dsh-v0.2.3-alpha.1/alpha.2）

> **⚠ 2026-11-27 基线仓换代**：上面的「depth=1 浅拉」是本库早期状态。现在 `<ws>/deepseek-harness` 已换成 **ghfast 拉取的完整克隆（**46 个 `dsh-v*` tag**、非 shallow、覆盖 0.1.0-rc.7 ～ 0.2.3-alpha.4）**，可做任意 tag 间 diff 与 `git show <tag>:<path>` 复核。早期那个 shallow 的独立旧仓 `dsh-repo`（29 tag、无 0.2.0 线）**已删除**——浅克隆缺 object 会给出「找不到该 tag/blob」的**假阴性**，本库曾因此误判过一次（详见 `dsh-docs-deliverables-skill` CHANGELOG 0.2.2）。本地分支已归档为 `_archive-dsh-repo-local/*.bundle`。
- 主干观察（仅观察，非版本节点）: 七轮记录的 `master` = **`2e39e70496`**（2026-11-18 18:58 +08），当时与 rc.5 tag 分叉（新增 18 包 / 删 1 包 / `capability-seams.md` 重写），根 `package.json` 版本仍 `0.2.2-rc.5`、未发版无 tag。**该观察已兑现**：那批在研内容随 `0.2.3-alpha.1` 整体进线（55 篇指南 + 47 处包重组），现 `master` tip = `4b399c39a6d1` = `0.2.3-alpha.2` tag 同 commit（merge 完成态，无在研分叉）
- Git tags: `dsh-v0.1.0-rc.7` ~ `dsh-v0.2.1-rc.5`，及 `dsh-v0.2.2-alpha.2` / `dsh-v0.2.2-alpha.3` / `dsh-v0.2.2-rc.1` ~ `dsh-v0.2.2-rc.5`（**0.2.2 线无 alpha.1 tag**）、`dsh-v0.2.3-alpha.1` / `dsh-v0.2.3-alpha.2` / `dsh-v0.2.3-alpha.3`（2026-11-28）/ `dsh-v0.2.3-alpha.4`（现 `alpha` 标，2026-12-05）
- **跨版本综述**: `roadmap-0.1.5-to-0.1.7-rc.2.md`（0.1.5 → 0.1.6 → 0.1.7-rc.2 三阶段必要性总述）；`v0.2.1-rc.1/README.md` 内含 0.2.1 线缝隙总账；`v0.2.1-alpha.3/` 起为最新增量目录链
- 侦察底稿: `_analysis_output/dsh016/RECON.md`（0.1.5-rc.2 → 0.1.6-alpha.1）、**`_analysis_output/dsh017/`**（`BRIEF.md` 写作规范 + `notes-added.txt` 区间新增 note 全清单 + `notes-index.txt`）
- 原始文章: `详解/ 第01-12篇`
- 项目文档: `项目架构总览.md`、`模块详解模板.md`

### 本轮（v0.1.7-rc.1）的核实口径

- 所有数字来自对 `deepseek-harness` 检出的**实测命令**（`git diff --shortstat` / `--name-status` / `git rev-list --count` / `git ls-tree`），命令清单内联在各篇文末。
- 官方一手材料优先级：`docs/subsystems/*`（子系统权威页）> `docs/persistence-changes/*`（持久化契约 + schema）> `.agents/notes/implemented/*`（设计依据）> 包 README > 代码。
- **`implemented/` 与 `proposed/` 严格区分**：本轮共发现 6 篇被误当作已落地的 `proposed` note（`config-only-hmr`、`python-sdk-directional-client`、`shell-env-key-declarations`、`retire-prompt-registry-change-event`、`omit-fs-payload-invariant`、`trim-session-query-convenience-api`），均已在对应篇目显式标注为提案。
- **行数统计口径**：本机 shell 实为 Windows PowerShell 5.1，`Get-Content | Measure-Object -Line` 与 `(Get-Content).Count` 读取含非 ASCII 的 UTF-8 无 BOM 文件会少算行数；请用 `[System.IO.File]::ReadAllLines($p).Count` 或 `git diff --numstat`。
- 各篇文末均设有"未核实项"清单；`12-engineering.md` 的未核实项经二次补做后从 6 条收窄到 4 条。

---

*最后更新: 2026-12-07（十一轮：**alpha.4 登记**——`dsh-v0.2.3-alpha.4`（`da0d984253`，2026-12-05 20:54 +08，737 commits / 4005 files / +141102 / −30538，Session 数据层拆包车 + Cordis 派发语义车：`dsh-session` 退化为纯库、改挂 `dsh-session-store`，Session 构造改走 `ctx.sessionData`，空 `seed: []` 不再写 `session/end-seed`（seq −1），`ctx.emit()` 聚合成 `AggregateError`；闸门 blob `2e4ca5736a77` 11 tag 连续同一、`SESSION_FORMAT_VERSION` 仍 4、`engines.node` 值不变），同轮补登 alpha.3 目录索引与提交数；`alpha` 标现值 = alpha.4，`latest`/`next` 仍 0.2.2-rc.5。九轮：**按完整克隆 44 tag 二次核对**——修正 alpha.2「零行为变化」口径为「运行时统一车：packages 零行为、构建工具实质变更」；基线仓由 shallow 的 dsh-repo 换成完整克隆。八轮：**0.2.3 线开线登记**——拉取并逐车核实 **0.2.3-alpha.1**（`d98f5d685192`，2026-11-22 00:45 +08，PR #8945，跨线重组车：7260 files、包结构 47 处重组、engines.node 地板抬升 `^24.22.3 \|\| >=26.13.1`、seams 重写新 10 缝、persistence +473 五类 event SHA 重算，闸门 blob `2e4ca5736a77` 跨线保持）与 **0.2.3-alpha.2**（`4b399c39a6d1`，16:50 +08，PR #8961，**运行时统一车**〔当轮误记为「工程/文档收尾车」，九轮已改判〕，node-24-22-3 指南落地）；**当轮 npm 态**为 `latest`=`next`=0.2.2-rc.5（稳定通道未动）、**`alpha` 由 0.2.2-alpha.3 换代至 0.2.3-alpha.2**（该 alpha 态于本轮变动）；master tip=`4b399c39a6` = alpha.2 tag 同 commit（merge 完成态，无在研分叉）。七轮：**npm dist-tag 复核——`latest` 已从 0.2.2-rc.1 上提至 0.2.2-rc.5（2026-11-19T05:43Z packument 实测，`latest`=`next`=rc.5、`alpha`=0.2.2-alpha.3）**；拉取上游 `master`（`2e39e70496`）确认其为**下一版在研树干**、与 rc.5 tag 分叉 5537 files 但版本号未 bump、闸门 blob 未变，已标注「勿据主干写白名单」。六轮：拉取并逐车核实 **0.2.2-rc.4**（`3f321d32bfe3`，2026-11-17，`CONTENT_REFUSED` 新错误码）与 **0.2.2-rc.5**（`9c2670d3bce5`，2026-11-18，搜索按模型路由自动选、0.2.2 线尾），补登 rc.2（大重构车）与 rc.3（deepseekChatImport）目录索引行；**当轮 npm 态**为 `latest`=0.2.2-rc.1、`next`=0.2.2-rc.5、`alpha`=0.2.2-alpha.3（该态已于七轮失效，见前）。上一轮 2026-11-06 五轮：0.2.2-rc.1 纯 bump 登记；2026-11-05 四轮 alpha.3；2026-10-31 三轮 rc.5 四件套；2026-10-28 二轮 alpha.2 + rc.4；2026-10-24 rc.3）*
