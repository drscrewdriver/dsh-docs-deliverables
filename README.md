# DeepSeek Harness 文档知识库

本目录是 DSH（DeepSeek Harness）的综合文档知识库，整合官方文档、社区讨论、源码解析、插件框架四大板块。

> **注意**：这些产物是为独立参考目的而收集的。本仓库没有 `deepseek-ai/DeepSeek-Harness` 的 PR 提交权限。

---

## 四大板块

| 板块 | 目录 | 来源 | 内容 |
|------|------|------|------|
| **官方文档** | `official-repo/` | GitHub 官方仓库 | docs/ 完整镜像（基于 `dsh-v0.2.1-rc.3`；rc.3↔rc.4 间 **docs/ 整目录零 diff**，镜像内容对 `dsh-v0.2.1-rc.4` 逐字成立；**rc.4↔rc.5 仅在 `docs/upgrade-guide/v0.2.1-rc.4/reasoning-body-props/` 新增 1 份三语 guide（其余 同基线零差异，本镜像未含 rc.5 新增部分，镜像可手动补或等下一轮基线刷新）**；726 文件 / 10 子目录，含 upgrade-guide、persistence-changes、defensive-patterns；生成物 schema/目录 JSON 不收录） |
| **社区讨论** | `dsh-discussion-summary/` | GitHub Discussions 6321 篇 | 高质量帖子、bug 分析、插件仓库归类、增量批次 |
| **源码解析** | `source-analysis/` | StudyDocs + 各版本 CHANGELOG | 架构总览 + 模块深度解析（v0.1.0-rc.5 首版 / **v0.4.1-alpha.2 最新**；0.1.6 起为大版本增量目录链） |
| **插件框架** | `plugin-framework/` | 开发实践文档 | 文件结构、版本策略、兼容性、投稿指南、插件骨架模板 |

此外还有：
- `website-reference-en/` / `website-reference-zh/` — 网站 reference 侧边栏导航索引
- `discussion-issues/` — 按子系统分解的 Discussion 故障排查文档（9 个子系统）
- `dsh-015-notes.md` — DSH 版本变更矩阵（0.1.1→0.1.5），含**插件侧模块可用性矩阵**（28模块×3版本档 + 8项能力接口变更），源码解析版本规划的导航伴侣
- `dsh-023-notes.md` — **0.2.2-rc.5 → 0.2.3-alpha.4 完整变更记录**：四车逐版「版本小计」（提交/文件/±行/换挡）+ 跨车守恒面横向对照 + 插件作者时间线，一条命令可复跑
- `plugin-framework/v0.4.0-migration.md` — **0.4.0 线迁移总览（0.4.0-alpha.1 开线 → alpha.2 功能面大车 → alpha.3 类型面收口 → rc.1 零动作车，含 §十六～§十九 与可复核命令）**：⚠ 跨 minor 上界 `<0.4.0-0` → `<0.5.0-0`；Cordis `4.2.2-alpha.3`（关联服务键 `.`→`:`、`ctx.on/once` `EventOptions`、删 `agentCarrier`）；`workflow`/`ralph` 整族移除；`tool-exec-host`→`exec-host-policy` + `HOST_NOT_ALLOWED`；Workspace/Schedule 存储域 v3；`AgentFactory.start()`、`agent/request-finish`；`auxiliary-model`；缝 140→141、槽 152→160、event 65→66（5 SHA 换值）、包 452→450、指南 283→318；逐版数据层在 `source-analysis/v0.4.0-alpha.1/`
- `plugin-framework/v0.3.0-migration.md` — **0.2.3-alpha.4 → 0.3.0 线迁移总览**（alpha.1 执行宿主改名车 → rc.1 线内收口 → rc.2 CUA 转内置设置 → rc.3 Computer Use 收口 → rc.4 bash `description` 执行期放宽 → rc.5 `pwsh` `description` 执行期放宽 + 终端卡识别收尾，含可复核命令；0.4.0 线另见 `plugin-framework/v0.4.0-migration.md`（0.4.0-alpha.1）；逐版数据层在 `source-analysis/v0.4.0-alpha.1/`、`source-analysis/v0.3.0-rc.5/`、`v0.3.0-rc.4/`、`v0.3.0-rc.3/`、`v0.3.0-rc.2/`、`v0.3.0-rc.1/`、`v0.3.0-alpha.1/`）
- `dsh-version-migration-guide.md` — 跨插件版本迁移统一指南（7+5插件适配经验 + 决策树 + 专项报告索引 + 生态插件依赖迁移明细 + 类型优化workaround）

> **本文件是目录结构介绍的唯一权威源。新增/移除目录后必须同步更新：四大板块表、目录结构树、「增量批次记录」表、推荐阅读路径。**

---

## 目录结构

```
dsh-docs-deliverables/
├── README.md                           ← 本文件（总导航）
├── dsh-015-notes.md                    ← 版本变更矩阵（0.1.1→0.1.5）+ 插件侧模块可用性矩阵
├── dsh-023-notes.md                    ← 版本变更记录（0.2.2-rc.5→0.2.3-alpha.4）：四车逐版小计 + 守恒面横比 + 作者时间线
├── dsh-version-migration-guide.md      ← 跨插件版本迁移统一指南
│
├── official-repo/                      ← 官方仓库 docs/ 完整镜像（基线 dsh-v0.2.1-rc.3，docs/ 内容与 rc.4 逐字相同）
│   └── docs/                           ← 726 文件 / 10 子目录（不含生成 JSON）
│       ├── architecture.md + .zh.md    ← 架构文档
│       ├── capability-seams.md 等      ← 顶层文档中英对（含 tool-catalog / persistence-catalog / graph-atlas 等）
│       ├── subsystems/                 ← 子系统文档（中英对 + i18n，201 文件）
│       ├── upgrade-guide/              ← 官方升级指南 6 版（v0.1.7-rc.2 ~ v0.2.1-alpha.4）
│       ├── persistence-changes/        ← 持久化契约变更记录（98 篇 md）
│       ├── defensive-patterns/         ← 防御式编程模式
│       ├── cordis-api/                 ← 6 个 API 文档
│       ├── cordis-tutorial/            ← Cordis 框架教程 7 篇
│       ├── cookbook/                   ← 开发手册 12 篇
│       ├── postmortem/                 ← 事故复盘 4 篇
│       ├── i18n/                       ← 翻译规则与术语
│       └── user/                       ← 用户指南文档
│
├── dsh-discussion-summary/             ← 社区讨论分析
│   ├── discussion-high-q/              ← 高质量深度帖子
│   ├── discussion-low-q/               ← 自动生成帖子
│   ├── bug-discussion/                 ← Bug 相关讨论
│   ├── type-plugins/                   ← 插件仓库归类（三档）
│   ├── dsh-discussion-comn/            ← 元讨论 / RFC 现状分析
│   ├── meta-chunks/                    ← 分块元数据（chunk-001..011）
│   └── incremental-2026-09-12/         ← 【增量批次】#5886–#6442 分析
│       ├── 增量分析报告.md              ← 14 个新增问题族 + 版本压力 + 高质量帖
│       ├── 插件展示增量.md              ← 67 篇插件展示 + 75 个仓库
│       └── bug讨论增量.md               ← 136 篇 Bug 类讨论
│
├── discussion-issues/                  ← Discussion → 子系统故障排查
│   ├── README.md                       ← 子系统索引 + 关键词趋势（已标注被 LLM 取代）
│   ├── 趋势报告-LLM.md                  ← 【权威】Bug 归类趋势（LLM 语义分类 6321 篇）
│   ├── _tools/                         ← 分类链路脚本（families / llm-classify / canon / 两个报告生成器）
│   ├── session-migration/              ← 【新】会话格式迁移失败 v0→v1→v2→v3
│   ├── session-fork/                   ← 【新】Fork 继承父会话队列
│   ├── llm-streaming/                  ← Developer role 不兼容
│   ├── session-projection/             ← 长会话加载失败
│   ├── web-server/                     ← 远程访问 403
│   ├── filesystem/                     ← Windows 中文路径截断
│   ├── subagent/                       ← 子代理模型继承
│   ├── code-runtime/                   ← Picker 工作器崩溃
│   └── token-meter/                    ← 性能退化
│
├── source-analysis/                    ← 源码深度解析
│   ├── README.md                       ← 版本矩阵索引 + 阅读路径
│   ├── v0.1.0-rc.5/                    ← 首版模块详解（14 篇）
│   │   ├── architecture-overview.md    ← 架构总览
│   │   ├── 01-vendor-cordis.md         ← Cordis 框架层
│   │   ├── 02-core-product.md          ← Core 产品主干
│   │   ├── 03-shell-capabilities.md    ← Shell 能力缝
│   │   ├── 04-llm-typer.md             ← LLM 与 Typer
│   │   ├── 05-execution-world.md       ← 执行世界
│   │   ├── 06-memory.md                ← 记忆系统
│   │   ├── 07-multi-agent.md           ← 多智能体
│   │   ├── 08-human-agent-governance.md← 人机协作与治理
│   │   ├── 09-cli-boot.md              ← CLI 与 Boot
│   │   ├── 10-gui-frontend-backend.md  ← GUI 前后端
│   │   ├── 11-protocol-sdk.md          ← 协议与 SDK
│   │   ├── 12-engineering.md           ← 工程体系
│   │   └── module-template.md          ← 模块详解模板
│   ├── v0.1.5-rc.2/                    ← 模块详解（13 篇）
│   │   ├── architecture-overview.md    ← 架构总览
│   │   ├── 01-cordis-framework.md      ← Cordis 框架层
│   │   ├── 02..08, 10..12-*.md         ← 各模块详解
│   │   ├── changelog-rc1-rc2.md        ← rc.1 → rc.2 变更
│   │   └── plugin-migration-guide.md   ← 插件侧迁移指引
│   ├── v0.1.6-alpha.1/                 ← 能力族矩阵 14 篇（ssh/ptc/browser/computer-use）
│   ├── v0.1.7-rc.1/                    ← 契约换代 14 篇（设置+清单+会话 V4）+ 跨两版 diff
│   ├── v0.1.7-rc.2/                    ← 增量目录（providers 拆分/动态工具更新）
│   ├── v0.2.0-rc.1/                    ← 世代门槛 + OTel 收口（14 篇基线沿用）
│   ├── v0.2.0-rc.2/                    ← 计时提问 two-settlements
│   ├── v0.2.1-alpha.1/                 ← Schedule 挂载制换代 + mods 桥 + 显示面换代
│   ├── v0.2.1-alpha.2/                 ← 编排/provider 面换代（breaking ×10、新缝 ×4、核心契约面零 diff）
│   ├── v0.2.1-alpha.3/                 ← Remote RBAC + CUA 成建制；JSONL/JobId/子代理 preset/槽名四类换代
│   ├── v0.2.1-alpha.4/                 ← 【闸门换代】engines.dsh 独裁 + peers→requirements；插件市场族进门
│   ├── v0.2.1-alpha.5/                 ← 收尾打磨：账号通知契约放宽、model.label 新槽、PTC 指令组合化
│   ├── v0.2.1-rc.1/                     ← 纯版本 bump（含 0.2.0-rc.2→0.2.1-rc.1 全程缝隙总账）
│   ├── v0.2.1-rc.2/                     ← 两新包进门（web-deepseek-api / model-label-1017）；契约面零断裂（provider 钉选 volatile 化除外）
│   ├── v0.2.1-rc.3/                     ← 导航条目自定义（slot +3）；New Session 空白复用（官方指南 1 篇）；DeepSeek 跟官方 /models
│   ├── v0.2.1-rc.4/                     ← 纯修复车：页签 tooltip 精化 + ACP stdout 保留×2；契约面零 diff
│   ├── v0.2.1-rc.5/                     ← 0.2.1 线现尾版（PR #7572）：契约精化车——reasoning body slot 换代（`rawText` 新增 + `text` 语义反转）；闸门/seams 零 diff；指南 1 篇
│   ├── v0.2.2-alpha.2/                  ← 【动态登记，非全量分析】0.2.2 线首 tag（现 master tip，2026-10-28）：换代段，缝隙四件套待做；alpha.1 未发布
│   ├── v0.2.2-alpha.3/                  ← 0.2.2 线次 tag（2026-11-03）：Schedule 重写 / SDK 命令系统 / fs-observation-policy 默认关 / context-menu・file-actions・fs-patch 新包；闸门零 diff
│   ├── v0.2.2-rc.1/                     ← 纯版本 bump（2026-11-04，11-04～11-19 间为 latest，现由 rc.5 接替）；deliverables 族专项分析已补入本目录
│   ├── v0.2.2-rc.2/                     ← 【大重构车 2026-11-11】桌面 Host cookie 431 根因修复（removeLegacyHostCookies + welcome 契约改造）；capability-seams 8 面重排；包 +6/−5；tool-present 错误分类学；指南集中补挂 47 篇；闸门零 diff
│   ├── v0.2.2-rc.3/                     ← 【小补丁车 2026-11-13】新实验服务 ctx.deepseekChatImport；其它面零 diff；当时只在 next（latest 尚指 rc.1）
│   ├── v0.2.2-rc.4/                     ← 【单主题修复车 2026-11-17】DeepSeek 拒答错误码 MALFORMED_RESPONSE → CONTENT_REFUSED（且拒答轮开始产出 usage 块）；liveshare worker 透传 ELECTRON_RUN_AS_NODE；实质 15 文件；闸门/seams/slot/vendor 全零
│   ├── v0.2.2-rc.5/                     ← 【搜索默认值换代车 2026-11-18，0.2.2 线尾；2026-11-19 起接掌 latest】base 删 searchProvider → dsh-web 按模型路由自动选（DeepSeek 路由走 Messages 服务端搜索）；WebSearchRequest 加 llmProvider；设置页 8 语文案改名；实质 53 文件
│   ├── v0.2.3-alpha.1/                  ← 【0.2.3 线开线·跨线重组车 2026-11-22】7260 files；包结构 47 处重组（connector/ 新域 9 包、experimental UI 转正、credentials→account）；engines.node 地板抬升 ^24.22.3；seams 重写新 10 缝；persistence 五类 event SHA 重算；slot +1 chat.aside；闸门 blob 跨线保持
│   ├── v0.2.3-alpha.2/                  ← 【运行时统一车 2026-11-22】packages 零行为（3 文件注释），但构建/发布工具实质变更（Node 24.22.3 统一 / Electron 44.11.5 / SDK exe 钉死 / CI 闸改显式开关）；node-24-22-3 指南落地；npm alpha 接掌本版
│   ├── v0.2.3-alpha.3/                  ← 【客户端换代车 2026-11-28】6033 files；React 18→19；三包转 immediately 动态包（值导出迁 <pkg>/client，包根只剩 apply() stub）；General Settings 行迁 group item 槽（slot +12/0）；新错误码 INVALID_TOOL_ARGUMENTS；闸门/SESSION_FORMAT/engines.node 零换挡
│   ├── v0.2.3-alpha.4/                  ← 【Session 数据层拆包车 2026-12-05】dsh-session 退化为纯库（服务提供者拆成 dsh-session-store）；Session 构造改 ctx.sessionData；空 seed 不再写 end-seed（seq −1）；ctx.emit 聚合 AggregateError；slot +2/−1；包 428→444；闸门 blob 11 tag 连续
│   ├── v0.3.0-alpha.1/                  ← 【0.3.0 线开线·执行宿主改名车 2026-12-11】3763 files；environment* 全族改名 exec-host*（包/缝/错误码/工具契约/持久字段/daemon 路径）；Session State Map 迁 ctx.sessionData（evaluateState 与投影 checkpoint 六方法删）；Agent 创建改 ctx.agents 且 agent-loop 的 agents 配置删除；sessionActivities→sessionPanelActivities；slot +5/0；seams +6/−3；持久化 7 个 SHA 换值；包 435→445；指南 255→277；闸门 blob 12 tag 连续但 peer 上界 <0.3.0-0 失效
│   ├── v0.3.0-rc.1/                     ← 【0.3.0 线内收口车 2026-12-12】693 files；`client-ui-rewind` 整包撤场（`ctx.rewind` 缝 −1、包 445→444；SessionOrigin 三变体与持久化数据面保留）；槽 +1 `conversation.session.panel.activity.item.actions`（活动条目五件）；CUA `blockAnimations` 偏好；闸门 13 tag 连续、Session 格式仍 4；指南 +1 挂 `v0.3.0-alpha.1/` 目录落地本车
│   ├── v0.3.0-rc.2/                     ← 【CUA 转内置设置车 2026-12-14】`@deepseek-ai/dsh-cua-bundle` 整包退役（宿主 `migrate-cua.ts` 自动迁移）；内置 `ui-cua` 行 `enabled` 默认 false；CUA 包群 `experimental/`→`computer-use/`（`frame-forwarding`→`shared-texture/`，包名不变）；槽 +1 `plugins.item.control`（keyed）；详情页锚 711/761/897/903；闸门 14 tag 连续；指南 +2、`latest` 与 `next` 同指本版
│   ├── v0.3.0-rc.3/                     ← 【Computer Use 收口车 2026-12-16】加性为主：新缝 `ctx.appCastOverlays` + 新 keyed 槽 `app-cast.overlay`、阻塞提问/审批的宿主级期限、两个默认值翻转、内置 `chat` preset 收紧工具面——面级数据见 `source-analysis/v0.3.0-rc.3/`，作者面向见 `plugin-framework/v0.3.0-migration.md` §二十
│   ├── v0.3.0-rc.4/                     ← 【bash `description` 执行期放宽车 2026-12-17】模型 schema 仍必填 `description`（`required: ['description','command']`）、执行期/回放接受省略（`BashToolArgs.description?`）；终端卡模型按「结果 `meta.cwd` 是否绝对」识别省略 description 的 bash；450 个 `package.json` 仅 version 行；闸门第 16 连续、会话格式 4、Node 地板值不变、缝 140/槽 152/持久化/工具目录/指南 283/包 452 全零 diff——面级数据见 `source-analysis/v0.3.0-rc.4/`，作者面向见 `plugin-framework/v0.3.0-migration.md` §二十一
│   ├── v0.3.0-rc.5/                     ← 【`pwsh` `description` 执行期放宽 + 终端卡识别收尾车 2026-12-23】`pwsh` 模型 schema 仍必填 `description`（`required: ['description','command']`）、执行期/回放接受省略（`PwshToolArgs.description?`）；终端卡模型省略 description 时 `bash`/`pwsh` 都凭结果绝对 `meta.cwd` 认一次性命令；`isSpilledShellCall` 改名扩义为 `isStatuslessShellCall` 并新增「超时转后台」尾标识别；450 个 `package.json` 仅 version 行；闸门第 17 连续、会话格式 4、Node 地板值不变、缝 140/槽 152/持久化/工具目录/config-catalog/指南 283/包 452 全零 diff——面级数据见 `source-analysis/v0.3.0-rc.5/`，作者面向见 `plugin-framework/v0.3.0-migration.md` §二十二
│   ├── v0.4.0-alpha.1/                 ← 【0.4.0 线开线车 2026-12-23 · 迄今单车间隙最大】rc.5→alpha.1 5486 files / +159633 / −100495；vendor cordis 4.2.1→4.2.2-alpha.3 家族（关联服务键 `.`→`:`、`ctx.on/once` 须 `EventOptions`、删 `agentCarrier`）；`workflow`/`ralph` 工具族移除；`tool-exec-host`→`exec-host-policy` + 会话允许主机列表（`HOST_NOT_ALLOWED`）；Workspace/Schedule 存储域 v3；`AgentFactory.start()`、`agent/request-finish`；新 `auxiliary-model` + 缝 `ctx.auxiliaryModel`；`agent-tool-presentation` 退役；缝 140→141、槽 152→160（−`connectors.actions`）、event 65→66（5 SHA 换值）、primitives +4、DOM 锚 711/761/897/903→578/629/861/866、包 452→450、指南 283→318（36 篇一次性新增跨四目录）；⚠ 跨 minor `<0.4.0-0` 拒载 → `<0.5.0-0`——面级数据见 `source-analysis/v0.4.0-alpha.1/`，作者面向见 `plugin-framework/v0.4.0-migration.md`
│   ├── v0.4.0-alpha.2/                 ← 【0.4.0 线内第二车 2026-12-26 · 功能面大车】Timer 改键 `std:timer`（`ctx.std.timer`，旧 `inject: ["timer"]` 不激活）；Forge 拆六子缝 `ctx.forge.{status,actions,code,review,discussion,viewer}` + `findByHead` resolve `ForgeFailure`；新缝 `ctx.sessionSearch` + 两新包、删一元 `session/search` → `sessionSearch`、模型搜索工具删参数加 `fields`；PTC 收敛 `scoped-repl`（删 `executionMode`/`scriptPersistence`/`replScoped`/`./configuration`）；`ctx.agentLoop.create` → `ctx.agents.create()`；Workspace Files `WorkspaceLocation`、`workspace/session-stop {sessionIds}`；subagent fork/team/client-commands/input-trigger/滚动标记/CUA helper/compaction 触发公式；缝 141→148（+7）、槽 160→161（+`conversation.input.reference.icon`）、event 66→66 但 11 SHA 换值、包 450→457（+7）、指南 318→333（+15）、vendor `*-alpha.4`（cordis 4.2.2-alpha.4）；闸门 blob 第 19 连续——面级见 `source-analysis/v0.4.0-alpha.2/`，作者面向见 `plugin-framework/v0.4.0-migration.md` §十六
│   ├── v0.4.0-alpha.3/                 ← 【0.4.0 线内第三车 2026-12-26 · 类型面收口 + 内部性能/CSS 重构】LLM map 声明（`MessageSourceMap`/`ContentBlockMap`/`FinishReasonMap`/`ModelModalityMap`）从 `@deepseek-ai/dsh-llm` 改到 `@deepseek-ai/dsh-llm/types`（仅类型检查，混用两模块名可能静默丢类型）；`transcript-width-variables` 指南本车落地（消息列重置 `--dsh-chat-content-width`/`--dsh-composer-card-max-width`）；缝表 −`ctx.config`（148→147，声明搬家 API 仍在）；槽 161、持久化、primitives、errors、settings、locale、工具目录、DOM 锚、包 457→457、vendor 全零 diff；指南 333→335（+2）；闸门 blob 第 20 连续——面级见 `source-analysis/v0.4.0-alpha.3/`，作者面向见 `plugin-framework/v0.4.0-migration.md` §十七
│   ├── v0.4.0-rc.1/                    ← 【0.4.0 线首个 RC 2026-12-26 · 零动作车】477 files 中 473 个 `package.json` 只改 `version` 串 + 4 个 `ui-settings-models` 8 语欢迎语文案/测试/快照（去掉「0.2 版本」硬编码）；vendor 18 包从 `*-alpha.4` 转正稳定线（cordis 4.2.2-alpha.4→**4.3.0**、cosmokit 1.11.0、schemastery 3.21.0、timer 1.4.0 …）源码 0 行改动；全部受监视面零事实 diff（闸门 blob 第 21 连续、会话格式 4、缝 147、槽 161、event 66、primitives、errors、settings、locale、DOM 锚、工具目录、指南 335、包 457→457）；npm `next`=0.4.0-rc.1（`alpha` 仍 0.4.0-alpha.3、`latest` 0.3.0-rc.5）——面级见 `source-analysis/v0.4.0-rc.1/`，作者面向见 `plugin-framework/v0.4.0-migration.md` §十八
│   ├── v0.4.0-rc.2/                    ← 【0.4.0 线维护车 2026-12-29】587 files / +2868 / −742；受监视 16 面仅指南 +1（`v0.4.0-rc.2/new-text-file-permissions`：POSIX 上 `write`/`apply_patch`/`ctx.fs.writeText` 新建文本文件默认 mode `0644`，原 `0600`）+ `engines` blob-only（version 行）；闸门 blob 第 22 连续、会话格式 4、缝 147、槽 161、event 66、primitives 224、errors 54、settings、locale、DOM 锚、工具目录、skill 缝、包 457、vendor 全零 diff；npm `latest`=`next`=0.4.0-rc.2 —— 面级见 `source-analysis/v0.4.0-rc.2/`，作者面向见 `plugin-framework/v0.4.0-migration.md` §二十
│   ├── v0.4.1-alpha.1/                 ← 【0.4.1 线开线车 2026-12-29 · 作者面向断裂回归】3996 files / +64766 / −27442；槽 161→163（+`permission.confirmation.content`、+`tool.call.annotation`）、primitives 224→229（+`DisclosureAccessoryProvider` 等 5 导出）、缝 147→149（+`cuaTools`、+`deepseekAccountNotifications`）、包 457→460（+`deepseek-account-notifications`/`tool-cua`/`shell-local`）、指南 336→353（+17 篇全挂 `v0.4.1-alpha.1/`）；Cordis 4.3.0→4.3.1-alpha.1 fiber 生命周期换代（`CordisError`→`FiberError`、`INACTIVE_EFFECT`→`NOT_LIVE`/`DISPOSED`、`fiber.uid`→`fiber.id`、`assertActive`→`assertLive`、`runtime.fibers` 变 Set、bail 遇 `false` 即停、signal 同步 abort）；`writeText`/`writeBytes` 第三参必填 `FsWriteOptions`；`SessionSnapshot.pendingSubmissions`→`inbox`、`admittingInputs` 必填；`agentPresets.recompose`→`select`；原生 CUA 改 preset 显式挂 `@deepseek-ai/dsh-tool-cua`；默认 `ptc` + 移除 Creator；闸门 blob 第 23 连续、会话格式 4、errors/persistence/DOM 锚/locale/skill 缝零 diff；npm `alpha`=0.4.1-alpha.1 —— 面级见 `source-analysis/v0.4.1-alpha.1/`，作者面向见 `plugin-framework/v0.4.1-migration.md`
│   ├── v0.4.1-alpha.2/                 ← 【0.4.1 线内维护车 2027-01-01 · 首个官方永久删除 API】2033 files（tree 级）；`IWorkspaces.deleteSession` + `capabilities.sessionDelete` + `deletingSessionIds`（实现者/替身 TS 拒收直至补齐；只读客户端免改）、primitives 229→232（`webImagePreviews`/`WebSourceImageView`/`WebImagePreview`，加性）、包 460→461（+`dsh-file-lock` 跨进程锁）、指南 353→365（+12：Cordis 8 篇族/api-session-removed 语义/MCP 截断/web_search 图搜/cordis-fiber-inject）；Cordis 4.3.1-alpha.1→4.3.1-alpha.3（vendor 41 files）；闸门 blob 第 24 连续、会话格式 4、缝 149/槽 163 不变；npm `alpha`=0.4.1-alpha.2 —— 面级见 `source-analysis/v0.4.1-alpha.2/`，作者面向见 `plugin-framework/v0.4.1-migration.md` §十七
│   ├── v0.1.5-rc.1/changelog-alpha1-rc1.md  ← alpha.1 → rc.1 变更
│   ├── v0.1.5-alpha.1/CHANGELOG.md
│   ├── v0.1.3-alpha.2/CHANGELOG.md
│   ├── v0.1.2-rc.1/                    ← CHANGELOG + permission-picker-icons.md
│   ├── v0.1.1-rc.2/CHANGELOG.md
│   └── v0.1.0-rc.7/CHANGELOG.md
│
├── plugin-framework/                   ← 插件开发框架
│   ├── README.md                       ← Plugin 开发总览导航
│   ├── file-structure.md               ← 标准插件文件结构
│   ├── distribution-strategy.md        ← 版本分发策略
│   ├── compatibility-guide.md          ← 兼容性指南
│   ├── submission-guide.md             ← awesome-dsh-plugin 投稿步骤
│   ├── v0.1.5-migration.md             ← 0.1.5 插件迁移专项
│   ├── v0.2.2-migration.md             ← 0.2.2 线迁移总览（primitives 导出面删除实测 + CSS Anchor 裁决；本树仅精选，plugin-framework/ 全量索引见其 README）
│   ├── v0.2.3-migration.md             ← 0.2.3 线迁移总览（Node 地板抬升 + 包重组 47 处迁址对照 + 新缝族 10 条 + persistence 五类 event SHA + 作者面向 VD 卡 ID 索引；§六点五 = 交接 0.3.0 线翻掉的两处结论）
│   ├── v0.3.0-migration.md             ← 0.3.0 线迁移总览（执行宿主改名车 + Session 状态层上移车，17 节：exec-host 全族改名对照 / sessionData state 上移 / agents 创建面 / sessionPanelActivities / 槽 +5 / 持久化 7 SHA / ⚠ peer 上界须抬 <0.4.0-0）
│   ├── computer-use-skill-changes.md    ← 官方 CUA skill 变化（0.2.2-rc.5→0.2.3-alpha.4）：guidance 文本 + 工具面 + a.4 五篇指南
│   └── dsh-plugin-template/            ← 可直接复制的插件骨架（含 client 半包）
│
├── website-reference-en/               ← 英文网站 reference 索引
│   └── README.md                       ← 65 页面分类导航表
│
└── website-reference-zh/               ← 中文网站 reference 索引
    └── README.md                       ← 65 页面中文分类导航表
```

---

## 推荐阅读路径

### 初学者路径

1. `official-repo/docs/architecture.md` — DSH 架构概览
2. `source-analysis/v0.1.0-rc.5/architecture-overview.md` — 架构深度解读
3. `source-analysis/v0.1.0-rc.5/01-vendor-cordis.md` — Cordis 框架基础
4. `source-analysis/v0.1.0-rc.5/02-core-product.md` — 产品主干

### 插件开发者路径

1. `plugin-framework/file-structure.md` — 标准文件结构
2. `plugin-framework/dsh-plugin-template/` — 可直接复制的插件骨架
3. `plugin-framework/compatibility-guide.md` — 兼容性设置
4. `plugin-framework/v0.1.5-migration.md` — 0.1.5 插件迁移专项
5. `plugin-framework/distribution-strategy.md` — 版本分发
6. `plugin-framework/submission-guide.md` — 市场投稿

### 故障排查路径

1. `dsh-015-notes.md` — 查看版本变更和 breaking changes
2. **`discussion-issues/趋势报告-LLM.md`** — **Bug 归类趋势权威报告**（Qwen3.6-35B-A3B 对全部 6321 篇逐帖语义分类）
3. `discussion-issues/` — 按子系统查找相关问题（索引见 `discussion-issues/README.md`）
4. `dsh-discussion-summary/bug-discussion/` — Bug 讨论汇总
5. `dsh-discussion-summary/incremental-2026-09-12/增量分析报告.md` — 最新批次问题族（#5886–#6442）

> **升级前必读**（针对 0.1.5 系列）：`discussion-issues/session-migration/` —— 会话格式 v0→v1→v2→v3 迁移链的拒载语义，是当前社区最高频的「历史会话永久打不开」根因。
>
> **⚠️ 方法学提醒**：`discussion-issues/README.md` 中的**关键词趋势已被 LLM 语义分类取代**。实测关键词法在同一语料上**误报 30.3%**、漏检 4.8%、与模型主族一致仅 4.5%，其绝对值与跨族比较不可用于决策，仅作方法对照保留。

### 深度研究路径

1. `source-analysis/v0.4.1-alpha.2/` — **最新 · 0.4.1 线内维护车**（`361c7c02`，2027-01-01 18:23 +08）：首个官方永久删除 API（`IWorkspaces.deleteSession` + `capabilities.sessionDelete` + `deletingSessionIds`）、primitives 229→232、包 460→461（+`dsh-file-lock`）、指南 353→365；Cordis 4.3.1-alpha.3 八篇族；作者面向见 `plugin-framework/v0.4.1-migration.md` §十七。上一车 `v0.4.1-alpha.1/` — 0.4.1 线开线车（`c66d095128`，2026-12-29 21:36 +08）：槽 161→163、primitives +5、缝 147→149（`cuaTools`/`deepseekAccountNotifications`）、包 457→460、指南 +17（353）；Cordis 4.3.1-alpha.1 fiber 生命周期改写（`FiberError`/`NOT_LIVE`/`DISPOSED`/`fiber.id`/`assertLive`/`Set`/bail 遇 `false`/signal 同步 abort）、`writeText` 必填 `FsWriteOptions`、`SessionSnapshot.inbox`、`agentPresets.select`、CUA preset opt-in、默认 `ptc`；作者面向见 `plugin-framework/v0.4.1-migration.md`。另：`v0.4.0-rc.2/`（维护车：POSIX 新建文本文件默认 `0644`，其它零 diff，见 `v0.4.0-migration.md` §二十）
2. `source-analysis/v0.4.0-rc.1/` — **0.4.0 线最终 RC · 零动作车**：0.4.0 线首个 RC（`a27af8b272`）：仅 package.json 版本串 473 个 + 欢迎语文案 4 文件 + vendor 18 包转正（cordis 4.3.0，源码零改）；全部受监视面零事实 diff。倒序：`source-analysis/v0.4.0-alpha.3/`（类型面收口：LLM map 声明改 `@deepseek-ai/dsh-llm/types`、transcript 宽度变量指南落地、缝表 −`ctx.config`）、`source-analysis/v0.4.0-alpha.2/`（功能面大车：Timer `std:timer`、Forge 六子缝、`ctx.sessionSearch`、PTC `scoped-repl`、`ctx.agents.create`、Workspace Files `WorkspaceLocation`；缝 141→148、槽 160→161、11 SHA 换值、包 450→457、指南 +15）、`source-analysis/v0.4.0-alpha.1/`（0.4.0 线开线车：Cordis 4.2.2-alpha.3 `:` 关联服务键、workflow/ralph 移除、exec-host-policy 改名 + 允许主机列表、Workspace/Schedule 存储域 v3、`auxiliary-model`、`AgentFactory.start()`、`agent/request-finish`；缝 140→141、槽 152→160、event 65→66、36 篇指南新增）；面级数据与命令体见该目录 `README.md`，作者面向总览见 `plugin-framework/v0.4.0-migration.md`；前六车：`source-analysis/v0.3.0-rc.5/`（`pwsh` description 执行期放宽 + 终端卡收尾车）、`source-analysis/v0.3.0-rc.4/`（bash `description` 执行期放宽车）、`source-analysis/v0.3.0-rc.3/`（Computer Use 收口车：新缝 `ctx.appCastOverlays` + 新槽 `app-cast.overlay`、审批宿主级期限、两个默认值翻转、`chat` preset 收紧）、`source-analysis/v0.3.0-rc.2/`（CUA 转内置设置车：`@deepseek-ai/dsh-cua-bundle` 整包退役、内置 `ui-cua` 行 `enabled`（当时默认 false，rc.3 已翻转为 true）、CUA 包群迁 `computer-use/`、槽 +1 `plugins.item.control`、闸门 14 tag 连续）、`source-analysis/v0.3.0-rc.1/`（线内收口·零动作车：`client-ui-rewind` 撤场、槽 +1 活动条目五件）、`source-analysis/v0.3.0-alpha.1/`（执行宿主改名车）；作者面向总览 `plugin-framework/v0.3.0-migration.md`。`dsh-023-notes.md` — **0.2.3 线四车总览**（逐版版本小计 + 守恒面横比 + 作者时间线）；逐版细节：`source-analysis/v0.2.3-alpha.4/`（Session 数据层拆包车——dsh-session→dsh-session-store、`ctx.sessionData`、空 seed 不再写 end-seed、`ctx.emit` 聚合 AggregateError、slot +2/−1、包 428→444）← `v0.2.3-alpha.3/`（**客户端换代车**：React 19 + 三包转动态包/`<pkg>/client` + General Settings group 槽 + `INVALID_TOOL_ARGUMENTS`）← `v0.2.3-alpha.2/` ← `v0.2.3-alpha.1/`（0.2.3 线开线·跨线重组车：包结构 47 处重组 + engines.node 地板抬升 + seams 重写新 10 缝 + persistence 五类 event SHA 重算 + slot +1 `conversation.chat.aside`；闸门 blob 跨线保持）；`v0.2.3-alpha.2/`（**运行时统一车**：把 Node 地板落实到桌面 lock / Electron / Python SDK exe / CI 闸四个载体；packages 零行为但工具实质变更；node-24-22-3 指南落地）；0.2.2 线链：`v0.2.2-rc.5/`（搜索默认值换代，线尾，现 latest）← `v0.2.2-rc.4/`（CONTENT_REFUSED）← `v0.2.2-rc.3/`（deepseekChatImport）← `v0.2.2-rc.2/`（大重构车）← `v0.2.2-rc.1/`（纯 bump）← `v0.2.2-alpha.3/` ← `v0.2.2-alpha.2/`；0.2.1 线增量链：`v0.2.1-rc.5/`（契约精化车：reasoning body slot `rawText` 新增 + `text` 语义反转）← `v0.2.1-rc.4/` ← `v0.2.1-rc.3/` ← `v0.2.1-rc.2/` ← `v0.2.1-rc.1/` ← `v0.2.1-alpha.5/` ← `v0.2.1-alpha.4/`（闸门换代）← `v0.2.1-alpha.3/`（RBAC/CUA）← `v0.2.1-alpha.2/`（编排换代）← `v0.2.1-alpha.1/`（挂载制/mods 桥）← `v0.2.0-rc.2/` ← `v0.2.0-rc.1/` ← `v0.1.7-rc.2/` ← `v0.1.7-rc.1/`（契约换代 14 篇）← `v0.1.6-alpha.1/`（能力族 14 篇）
3. `source-analysis/v0.1.5-rc.2/` — 模块详解（13 篇，含插件迁移指引）；`source-analysis/v0.1.0-rc.5/` — 首版模块详解（14 篇，架构基线）
4. `official-repo/docs/subsystems/` — 子系统官方文档（201 文件，中英对 + i18n）
5. `dsh-015-notes.md`（0.1.1→0.1.5）/ `dsh-023-notes.md`（0.2.2-rc.5→0.2.3-alpha.4）— 版本演进脉络

---

## 版本说明

- **官方文档镜像**: 基线 `dsh-v0.2.1-rc.3`（2026-10-23；rc.3↔rc.4 间 docs/ 整目录零 diff，镜像对 `dsh-v0.2.1-rc.4`（`504a01a957`，2026-10-26）仍逐字成立；rc.4↔rc.5 仅在 `docs/upgrade-guide/v0.2.1-rc.4/reasoning-body-props/` 新增一份三语 guide，镜像未同步拉取该新增；含 upgrade-guide / persistence-changes / defensive-patterns，生成 schema/目录 JSON 不收录；**已手动补入 `deliverables.md` Patch calls 段 + `tool-catalog.md` present 描述/inject 更新（源自 0.2.2-rc.1）**；**另已手动补入 0.2.2 线两篇新指南：`upgrade-guide/v0.2.2-rc.3/deepseek-refusal-code/`（三语，源自 rc.4）与 `upgrade-guide/v0.2.2-rc.4/web-search-deepseek-model-default/`（三语，源自 rc.5），镜像内 upgrade-guide 现 45 篇 guide.md**）。⚠ **0.3.0-alpha.1 的 `tool-catalog.md` 变化（`dsh-tool-environment`→`dsh-tool-exec-host`、新增 `list_host`）未回填镜像**——基线 rc.3 的 `tool-catalog.md` **根本没有 `tool-environment` 这一行**（该工具包晚于 rc.3 才进目录），凭空插入等于伪造基线；实证与差异记录在 `plugin-framework/v0.3.0-migration.md` §二之补与 `source-analysis/v0.3.0-alpha.1/`，镜像待下一次基线刷新一并拉齐
- **源码解析**: 首版基于 v0.1.0-rc.5 快照；**最新增量为 v0.4.1-alpha.2（0.4.1 线内维护车 · 首个官方永久删除 API；见 `source-analysis/v0.4.1-alpha.2/`，作者面向总览见 `plugin-framework/v0.4.1-migration.md` §十七）；此前 v0.4.1-alpha.1（0.4.1 线开线车 · 作者面向断裂回归，见 `source-analysis/v0.4.1-alpha.1/`）、0.4.0 线最终为 v0.4.0-rc.2（维护车：POSIX 新建文本文件默认 0644，见 `source-analysis/v0.4.0-rc.2/`）**；0.4.0 线内已补齐 alpha.1 → alpha.2（功能面大车：Timer `std:timer`、Forge 六子缝、`ctx.sessionSearch`、PTC `scoped-repl`、`ctx.agents.create`；缝 141→148、槽 160→161、11 SHA 换值、包 450→457、指南 +15）→ alpha.3（类型面收口：LLM map 声明改 `@deepseek-ai/dsh-llm/types`、transcript 宽度变量指南落地、缝表 −`ctx.config`、指南 +2、包 457、vendor 零 diff）→ rc.1（仅版本串 473 + 欢迎语 4 文件 + vendor 转正 cordis 4.3.0，零事实 diff）。0.4.0 线首车 alpha.1 = 0.4.0 线首车：alpha.1 = vendor cordis 4.2.2-alpha.3 家族 + workflow/ralph 移除 + exec-host-policy + Workspace 存储 v3 + auxiliary-model（缝 140→141、槽 152→160、event 65→66、包 452→450、指南 283→318；⚠ 跨 minor 上界 `<0.4.0-0` 失效须 `<0.5.0-0`）。0.3.0 线六车齐全：alpha.1 = 执行宿主改名车、rc.1 = 线内收口（`client-ui-rewind` 撤场、活动条目五件）、rc.2 = CUA 转内置设置车（`cua-bundle` 退役、包群迁 `computer-use/`、槽 +1 `plugins.item.control`）、rc.3 = Computer Use 收口车（新缝 `ctx.appCastOverlays` + 新槽 `app-cast.overlay`、阻塞提问/审批宿主级超时、**`ui-cua.enabled` 与 `offerSkill` 默认值 false→true**、内置 `chat` preset 收紧工具面）、rc.4 = bash `description` 执行期放宽车（模型 schema 仍必填 `description`、执行期/回放接受省略；终端卡模型按结果 `meta.cwd` 是否绝对路径识别省略 description 的 bash；闸门 blob 第 16 连续、包 452→452）、rc.5 = `pwsh` `description` 执行期放宽 + 终端卡识别收尾车（`pwsh` 镜像 rc.4、识别扩到 `pwsh`、`isStatuslessShellCall` 新增超时转后台尾标；闸门 blob 第 17 连续、包 452→452）。0.2.3 线四车全覆盖（总览见 `dsh-023-notes.md`）：alpha.1 = 跨线重组车（包 383→406、engines.node 地板抬升、55 篇指南整批进线）；alpha.2 = **运行时统一车**（四个分发载体钉到同一 Node 24.22.3）；alpha.3 = **客户端换代车**（React 19、三包转 `immediately` 动态包、`INVALID_TOOL_ARGUMENTS`）；alpha.4 = **Session 数据层拆包车**（`dsh-session` 纯库化 + `ctx.sessionData` + `ctx.emit` 聚合语义）；闸门 blob 11 tag 连续保持。0.3.0-alpha.1 = **执行宿主改名车**（`environment*`→`exec-host*` 全族、State Map 迁 `ctx.sessionData`、Agent 创建改 `ctx.agents`、`sessionActivities`→`sessionPanelActivities`；闸门 blob 12 tag 连续，但 peer 上界 `<0.3.0-0` 已不覆盖本车）。0.2.2 线各版（alpha.2/alpha.3/rc.1..rc.5）已全部登条目；另附 rc.7 / 0.1.1-rc.2 / 0.1.2-rc.1 / 0.1.3-alpha.2 / 0.1.5-alpha.1 / 0.1.5-rc.1 的 CHANGELOG；0.2.1 线各版四件套 + 插件迁移指引；deliverables 族专项分析见 v0.2.2-rc.1/README
- **社区讨论**: 基于 GitHub Discussions **6321 篇**帖子（#13–#6442）
- **DSH 运行版本**: 0.1.1-rc.2（主机环境）

## 增量批次记录

| 批次 | 覆盖范围 | 篇数 | 主要产出 |
|---|---|---|---|
| 基线 | #13–#5885 | 5779 | `DSH讨论区全量分析报告.md`、插件三档归类 |
| **2026-09-12** | **#5886–#6442** | **544** | 14 个新增问题族、2 个新子系统文档（session-migration / session-fork）、75 个新插件仓库 |
| **2026-12-27** | **dsh-v0.4.0-alpha.1 → alpha.2 → alpha.3 → rc.1**（第十五轮同步，0.4.0 线内三车） | 3 | 新增 `source-analysis/v0.4.0-alpha.2/`（功能面大车：Timer `std:timer`、Forge 六子缝、`ctx.sessionSearch`、PTC 收敛、`ctx.agents.create`、Workspace Files `WorkspaceLocation`；缝 141→148、槽 160→161、11 SHA 换值、包 450→457、指南 +15）、`v0.4.0-alpha.3/`（LLM map 声明改 `@deepseek-ai/dsh-llm/types`、transcript 宽度变量指南落地、缝表 −`ctx.config`、指南 +2）、`v0.4.0-rc.1/`（零动作车：版本串 + 欢迎语 + vendor 转正）；`plugin-framework/v0.4.0-migration.md` §十六～§十九；`compatibility-guide.md` §三十七～§三十九；版本矩阵 + 三行、Breaking 速查 + 三行；npm `next`=0.4.0-rc.1、`alpha`=0.4.0-alpha.3、`latest`=0.3.0-rc.5 |
| **2026-12-30** | **dsh-v0.4.0-rc.2 → dsh-v0.4.1-alpha.1**（第十六轮同步，跨 0.4.0→0.4.1 线） | 2 | 新增 `source-analysis/v0.4.0-rc.2/`（维护车：POSIX 新建文本文件默认 `0644`，其余 14 面零 diff）、`source-analysis/v0.4.1-alpha.1/`（0.4.1 开线 · 作者面向断裂回归：槽 +2、primitives +5、缝 +2、包 +3、指南 +17；Cordis 4.3.1-alpha.1 fiber 生命周期、`writeText` 必填 `FsWriteOptions`、`SessionSnapshot.inbox`、`agentPresets.select`、CUA preset opt-in、默认 `ptc`）；`plugin-framework/v0.4.0-migration.md` §二十 + 新增 `plugin-framework/v0.4.1-migration.md`；`compatibility-guide.md` §四十～§四十一；版本矩阵 +2 行、Breaking 速查 +2 行（并修好 3 条坏行）；npm 2026-12-30：`latest`=`next`=0.4.0-rc.2、`alpha`=0.4.1-alpha.1 |
| **2027-01-02** | **dsh-v0.4.1-alpha.1 → alpha.2**（第十七轮同步，0.4.1 线内） | 1 | 新增 `source-analysis/v0.4.1-alpha.2/`（线内维护车：首个官方永久删除 API `IWorkspaces.deleteSession` + primitives +3 + 包 +1 `dsh-file-lock` + 指南 +12；Cordis 4.3.1-alpha.3）；`plugin-framework/v0.4.1-migration.md` §十七；`compatibility-guide.md` §四十二；版本矩阵 +1 行、Breaking 速查 +1 行；npm 2027-01-02：`alpha`=0.4.1-alpha.2、`latest`=`next`=0.4.0-rc.2 |

**#5886–#6442 批次核心结论**：

1. **版本压力迁移** — 讨论焦点从 `0.1.2-rc.1` 转向 `0.1.5-rc.1`/`rc.2`（提及 322/165 次）
2. **迁移链成为最大破坏源** — `session-migration` + `session-history-unreadable` 共 53 篇，根因是**整份拒载**语义
3. **全新增问题族** — Fork 继承父会话队列（18 篇）、Windows reveal 静默失败（15 篇）、client bundle 陈旧（16 篇）
4. **插件生态** — 67 篇新展示帖，75 个新仓库链接

## 板块间交叉引用

| 从 → 到 | 关联 |
|----------|------|
| `source-analysis/` → `official-repo/docs/subsystems/` | 源码解析与官方子系统文档对照 |
| `plugin-framework/` → `source-analysis/` | 插件框架与内部架构的连接点 |
| `discussion-issues/` → `official-repo/docs/subsystems/` | Discussion 问题映射到官方子系统 |
| `dsh-015-notes.md` → `source-analysis/` | 版本变更矩阵指导源码解析版本规划 |
| `dsh-discussion-summary/` → `discussion-issues/` | 讨论汇总分解为子系统故障排查 |
| `incremental-2026-09-12/` → `discussion-issues/` | 增量问题族展开为子系统排查文档 |

---

## 致谢

本知识库整合了以下开源项目与社区贡献者的工作：

| 贡献者 | 项目 | 贡献内容 |
|--------|------|----------|
| [jarvislee90s](https://github.com/jarvislee90s-dot/dsh-deepseek-harness-StudyDocs) | dsh-deepseek-harness-StudyDocs | 12 篇源码深度解析文章 + v0.1.0-rc.5 源码快照，构成 `source-analysis/v0.1.0-rc.5/` 的核心内容 |
| [BananaSoldier01](https://github.com/BananaSoldier01/dsh-tidychat) | dsh-tidychat | DSH Web 会话时间线整理插件，其 v0.2.6→v0.2.7 的适配经验为 `compatibility-guide.md` 提供了实战基础 |
| [OldLigant](https://github.com/OldLigant) | dsh-session-search-toggle | 同名多版本分发策略的贡献者，`distribution-strategy.md` 的分发方案来源于此 |
| [deepseek-ai](https://github.com/deepseek-ai/deepseek-harness) | DeepSeek Harness | 官方仓库文档镜像 + git tags 版本分析的基础 |
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | awesome-dsh-plugin | 社区插件市场，`submission-guide.md` 的投稿规范来源 |

---

> **2026-12-18 更新（十三轮）**：登记 `dsh-v0.3.0-rc.4`（`22a53e17f6`，2026-12-17 18:45:39 +08，PR #10727，`next` 通道）——**bash `description` 执行期放宽车**：模型 schema 仍必填 `description`，执行期/回放接受省略；终端卡模型按「结果 `meta.cwd` 是否绝对」识别省略 description 的 bash。新增 `source-analysis/v0.3.0-rc.4/`，矩阵/速查各一行；`plugin-framework/v0.3.0-migration.md` 增 §二十一（原可复核命令节顺延为 §二十二）；`plugin-framework/compatibility-guide.md` 增 §三十四。npm：`latest`=0.3.0-rc.3、`next`=0.3.0-rc.4、`alpha`=0.3.0-alpha.1。

> **2026-12-24 更新（十四轮）**：登记 `dsh-v0.3.0-rc.5`（`42235f1263`，2026-12-23 14:40:44 +08，PR #11026，`next` 通道）——**`pwsh` `description` 执行期放宽 + 终端卡识别收尾车**：`pwsh` 模型 schema 仍必填 `description`、执行期/回放接受省略；终端卡模型省略 description 时 `bash`/`pwsh` 都凭结果绝对 `meta.cwd` 认一次性命令；`isSpilledShellCall` 改名扩义为 `isStatuslessShellCall` 并新增「超时转后台」尾标识别（留在通用行、不推断退出码）。新增 `source-analysis/v0.3.0-rc.5/`，矩阵/速查各一行；`plugin-framework/v0.3.0-migration.md` 增 §二十二（原可复核命令节顺延为 §二十三并加 rc.5 命令块）；`plugin-framework/compatibility-guide.md` 增 §三十五。npm：`latest`=0.3.0-rc.4、`next`=0.3.0-rc.5、`alpha`=0.4.0-alpha.1。

> **2026-12-24 更新（十四轮续）**：登记 `dsh-v0.4.0-alpha.1`（`e018ed8b99`，2026-12-23 21:11:00 +08，PR #11071，`alpha` 通道）——**0.4.0 线开线车，迄今单车间隙最大**：rc.5→alpha.1 5486 files / +159633 / −100495；36 篇指南一次性新增（跨 rc.2/rc.3/rc.4/alpha.1 四目录）+1 删。新增 `source-analysis/v0.4.0-alpha.1/` 与 `plugin-framework/v0.4.0-migration.md`，矩阵/速查各一行；`plugin-framework/compatibility-guide.md` 增 §三十六。⚠ 跨 minor `<0.4.0-0` 对 0.4.0-alpha.1 同样拒载 → `<0.5.0-0`。Cordis 4.2.2-alpha.3（`.`→`:` 关联服务键、`ctx.on/once` `EventOptions`、删 `agentCarrier`）；`workflow`/`ralph` 移除；`exec-host-policy`；Workspace/Schedule 存储域 v3；`auxiliary-model`。npm：`latest`=0.3.0-rc.4、`next`=0.3.0-rc.5、`alpha`=0.4.0-alpha.1。

> **2026-12-27 更新（第十五轮）**：`dsh-v0.4.0-alpha.1` 基线上补齐 **0.4.0-alpha.2 / 0.4.0-alpha.3 / 0.4.0-rc.1** 三个版本目录与矩阵/速查行（gap 清零）。alpha.2 `22f5e5ba5f` 功能面大车（2447 files；缝 141→148、槽 160→161、11 event SHA 换值、包 450→457、指南 318→333、vendor `*-alpha.4`、闸门第 19 连续）；alpha.3 `aea4633933` 类型面收口（LLM map 声明改 `/types`、宽度变量指南落地、缝表 −`ctx.config` 148→147、指南 333→335、包 457→457）；rc.1 `a27af8b272` 零动作车（477 files = 473 清单版本串 + 4 欢迎语文件，vendor 转正 cordis 4.3.0，全部受监视面零事实 diff、闸门第 21 连续）。npm 2026-12-27 实测：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、`next`=0.4.0-rc.1。


> **2026-12-30 更新（第十六轮）**：补齐 **0.4.0-rc.2** 与 **0.4.1-alpha.1** 两车。rc.2（`29eacede0b`，npm 2026-12-29 19:51:58 +08）：587 files / +2868 / −742，唯一指南 `v0.4.0-rc.2/new-text-file-permissions`——POSIX 上 `write`/`apply_patch`/`ctx.fs.writeText` 新建文本文件默认 `0644`（原 `0600`）；其余受监视面零事实 diff（闸门 blob 第 22 连续、缝 147、槽 161、包 457）。alpha.1（`c66d095128`，npm 21:36:14 +08）：3996 files / +64766 / −27442，**作者面向断裂回归**——槽 161→163（`permission.confirmation.content`、`tool.call.annotation`）、primitives 导出 224→229、缝 147→149（`cuaTools`、`deepseekAccountNotifications`）、包 457→460、指南 336→353（+17 篇全在 `v0.4.1-alpha.1/`）、工具目录变；Cordis `4.3.1-alpha.1`（`FiberError`、`NOT_LIVE`/`DISPOSED`、`fiber.id`、`assertLive`、`runtime.fibers` Set、bail 遇 `false`、signal 同步 abort）；`writeText`/`writeBytes` 第三参必填 `FsWriteOptions`；`SessionSnapshot.pendingSubmissions`→`inbox`、`ChatFlowOwnerProps.admittingInputs` 必填；`agentPresets.recompose`→`select`；原生 CUA 需 preset 显式挂 `@deepseek-ai/dsh-tool-cua`；Web/Desktop 默认 `ptc` + Creator preset 移除；浏览器 unary Remote 二进制改 `Blob`；`SourceErrorCode` 去 `SOURCE_DISPOSAL_FAILED`；pi-ai 1.12 目录收缩；侧栏文本预览走 Code viewer；安装目录内 workspace 新错 `workspace/installation-directory`；闸门 blob 第 23 连续、会话格式 4、errors/persistence/DOM 锚/locale/skill 缝零 diff。npm 2026-12-30 实测：`latest`=`next`=0.4.0-rc.2、`alpha`=0.4.1-alpha.1。
