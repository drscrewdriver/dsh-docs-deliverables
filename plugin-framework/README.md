# Plugin Framework

DSH 插件开发框架文档。涵盖标准文件结构、版本分发策略、兼容性指南、v0.1.5 / v0.1.7 / v0.2.0 迁移指南、awesome-dsh-plugin 投稿。

> **⚠️ 2026-10-04 更新（`dsh-v0.2.1-alpha.1`）**：核心契约仍零 diff（peer 校验 / manifest / settings / 加载器 / 会话 V4），peer 范围 `>=0.2.0-rc.1 <0.3.0-0` **继续免改**；但有 **三类必做项**（官方升级指南 4 篇）：①**subpath 插件显示换代**——不再读 `<subpath>/package.json`，标题/简介只认 locale `meta`、图标只认导出 `<subpath>/icon`；②**runtime invariants 全家删除**——引用行加载失败、四发射器不再 rethrow `INVARIANT`；③**schedule-bundle 退役**——Web 组合全挂载 + preset 声明 `time-context`/四工具（新包 `tool-schedule`），顶层 `time-context` override 不再命中。行为面：GUI 装包/启停后运行时解析**即时刷新**（覆盖安装仍需重启）、HMR 纯配置 manifest 不再触发模块重载、composer stats dock 拆 `activity`/`usage`、Claude Code mods 桥进门——见 [v0.2.0-migration.md](v0.2.0-migration.md) §九 与 [../source-analysis/v0.2.1-alpha.1/plugin-migration-guide.md](../source-analysis/v0.2.1-alpha.1/plugin-migration-guide.md)。

> **✅ 2026-09-30 更新（`dsh-v0.2.0-rc.2`）**：rc.2（187 commits）**没有任何插件契约变化**——peer 兼容性校验 / manifest / settings 核心 / 加载器 / HMR 零 diff，会话格式保持 V4，无新增包。**rc.1 的迁移动作清单在 rc.2 宿主上原样适用、零新增必做项**（peer 范围 `>=0.2.0-rc.1 <0.3.0-0` 天然覆盖 rc.2）。rc.2 新增 `ask_user_question` `mode: 'timed'` 计时提问（**opt-in，默认组合的 legacy schema 不变**）与问题卡契约增量字段——见 [v0.2.0-migration.md](v0.2.0-migration.md) §八 与 [../source-analysis/v0.2.0-rc.2/plugin-migration-guide.md](../source-analysis/v0.2.0-rc.2/plugin-migration-guide.md)。

> **✅ 2026-09-29 更新（`dsh-v0.2.0-rc.1`）**：0.2.0 **没有 API 层破坏性变更**（manifest / settings API / 加载器 / HMR / slot / 会话格式 V4 全部未动），但 **peer 世代门槛**会把 `>=0.1.7-rc.1 <0.2.0-0` 的插件**挡在安装之外**（semver 中 `0.2.0-0` < `0.2.0-rc.1`）。peer 范围改 `>=0.2.0-rc.1 <0.3.0-0` 即可，另需复核 Schedule 三 id 与 `displayTitle` 空串语义——见 [v0.2.0-migration.md](v0.2.0-migration.md)。

> **⚠️ 2026-09-25 重要更新（`dsh-v0.1.7-rc.1`）**：本版有 **6 项必须动手的破坏性变更**，其中 `settings.installSection()` 已从宿主**完全删除**（无兼容垫片），`settings.plugin.item` 席位已移除，`$DSH_HOME/settings.yaml` 已移除，且**兼容性校验读的是 `peerDependencies` 而不是 `engines.dsh`**。若你在 0.1.5/0.1.6 上维护插件，请**先读 [v0.1.7-migration.md](v0.1.7-migration.md)**。

## ⭐ 标准插件骨架（快速开始）

> **`dsh-plugin-template/`** — 可直接复制的完整插件脚手架，已包含全部标准文件结构、跨版本兼容模式、构建脚本。

```bash
# 1. 复制骨架
cp -r dsh-plugin-template /path/to/your-plugin

# 2. 替换占位符
#    - package.json → name, repository, dsh.bundle.patch id
#    - dsh.plugin.json → id, name, description
#    - cordis.patch.yml → id, name
#    - src/client/index.ts → 你的业务逻辑
#    - README → 你的描述

# 3. 安装依赖 + 构建
cd your-plugin
npm install
npm run build

# 4. 安装到 DSH
dsh plugin --profile web add /path/to/your-plugin
```

骨架已实现：
- ✅ `dsh.bundle` manifest + `cordis.patch.yml`（投稿 B.2 要求）
- ✅ `peerDependencies` 预留位（投稿 B.3 要求，按需填入 `@deepseek-ai/*`）
- ✅ 跨版本 settings API（installSection / register 回退）
- ✅ `__ModuleLoader__` 客户端 bundle 构建
- ✅ 标准目录结构（file-structure.md TS 为主模式）

---

## 文档目录

| 文件 | 主题 | 适用场景 |
|------|------|----------|
| [file-structure.md](file-structure.md) | 标准插件文件结构 | 新建插件时的文件组成参考 |
| [distribution-strategy.md](distribution-strategy.md) | 版本分发策略 | 同一 npm 包名适配不同 DSH 版本 |
| **[version-line-sync.md](version-line-sync.md)** | **多版本线同步（兼容分支治理）** | **主线前进、兼容线落后的定期同步：先量 merge 成本与独有价值，再选树对齐；把两线差异写成脚本 + 断言，用钉死的 SHA 当基线** |
| [compatibility-guide.md](compatibility-guide.md) | 兼容性指南 | peerDeps、breaking changes、升级路径；**§二十一 = v0.1.6/0.1.7 源码实证速查；§二十二 = v0.2.0 速查（22.4 = 0.2.1-alpha.1 增量）；§二十三 = 会话导航静默删除；§二十六 = v0.2.2 导出面删除接缝速查；§三十 = 0.3.0-alpha.1 执行宿主改名接缝速查；§三十一 = 0.3.0-rc.1 线内收口接缝速查（rewind 撤场 / 槽 +1 / CUA 偏好族 / 代码面零动作）；§三十二 = 0.3.0-rc.2 CUA 转内置设置接缝速查；§三十三 = 0.3.0-rc.3 Computer Use 收口接缝速查；§三十四 = 0.3.0-rc.4 bash `description` 执行期放宽接缝速查；§三十五 = 0.3.0-rc.5 `pwsh` `description` 执行期放宽 + 终端卡识别收尾接缝速查；§三十六 = 0.4.0-alpha.1 开线车接缝速查（Cordis 4.2.2-alpha.3 `:` 关联服务键 / workflow·ralph 移除 / exec-host-policy / workspace v3 / auxiliaryModel）；§四十 = 0.4.0-rc.2 维护车接缝速查（POSIX 新建文本文件默认 0644）；§四十一 = 0.4.1-alpha.1 开线车接缝速查（槽 +2 / primitives +5 / 缝 +2 / Cordis 4.3.1-alpha.1 fiber 生命周期 / agentPresets.select / writeText 必填 FsWriteOptions / SessionSnapshot.inbox / CUA preset opt-in / 默认 ptc）；§四十二 = 0.4.1-alpha.2 线内维护车接缝速查（首个官方永久删除 API `IWorkspaces.deleteSession` / primitives +3 / Cordis 4.3.1-alpha.3 八篇族 / MCP 截断 / web_search 图搜）** |
| **[v0.2.0-migration.md](v0.2.0-migration.md)** | **v0.2.0 迁移指南（可操作版）** | **无 API breaking，但 peer 世代门槛（`<0.2.0-0` 挡安装）、`displayTitle` 空串、`forkSession` / composer 契约扩展、`ctx.otel` / `ctx.productAnalytics` 新服务；§八 = rc.2 增量；§九 = 0.2.1-alpha.1 增量（Schedule 挂载制换代取代 §二处方 + subpath 显示与 invariants 必做项）** |
| **[v0.2.1-migration.md](v0.2.1-migration.md)** | **0.2.1 线迁移总览（合并处方主文档）** | 0.1.7/0.2.0 → 0.2.1（alpha.1～rc.4）：闸门双时代判世代（纯 peer / engines.dsh 裁决）、逐段证据在 source-analysis/v0.2.1-* |
| **[v0.2.2-migration.md](v0.2.2-migration.md)** | **0.2.2 线迁移总览（事故驱动）** | primitives `useAnchoredPosition` 导出面删除实测边界（rc.2，非指南标题版 alpha.2）；CSS Anchor 迁移三选一裁决；能力降级仅限 W3C 标准探测；peer 四条写法纪律 |
| **[v0.2.3-migration.md](v0.2.3-migration.md)** | **0.2.3 线迁移总览（前置建档）** | **宿主 Node 地板抬升 `^24.22.3 \|\| >=26.13.1`（部署/CI 钉版跟进）；包结构 47 处重组迁址对照表（走 `ctx.*` 公开缝零动作）；新缝族 10 条（deepseekAuth 等，全加性）；持久化五类 event SHA 重算按 SHA 分支；闸门九 tag 同 blob、枚举串加 0.2.3-alpha 两行** |
| **[v0.3.0-migration.md](v0.3.0-migration.md)** | **0.3.0 线迁移总览（前置建档）** | **执行宿主改名车 + Session 状态层上移车**（跨 minor 开线）：`environment*`→`exec-host*` 全族改名（包/缝/错误码/工具契约/持久字段/daemon 路径）；State Map 迁 `ctx.sessionData`（`evaluateState` 与投影 checkpoint 六方法删）；Agent 创建改 `ctx.agents` 且 `agent-loop` 的 `agents` 配置删除即校验失败；`ctx.sessionActivities`→`ctx.sessionPanelActivities`；槽 +5；pi-ai 1.9 / PTC 协议 6 / CUA 三码；持久化 7 个 SHA 换值；**⚠ peer 上界 `<0.3.0-0` 已不覆盖本车，须抬到 `<0.4.0-0`** |  
| **[v0.4.0-migration.md](v0.4.0-migration.md)** | **0.4.0 线迁移总览（0.4.0-alpha.1 开线）** | **迄今单车间隙最大**（rc.5→alpha.1：5486 files / +159633 / −100495；36 篇指南一次性新增）：⚠ **跨 minor 上界 `<0.4.0-0` 对 0.4.0-alpha.1 同样拒载 → 抬 `<0.5.0-0`**（闸门 blob 第 18 连续但版本串换线）；Cordis `4.2.2-alpha.3` 家族三变更（关联服务键 `.`→`:`、`ctx.on/once` 须 `EventOptions` 对象、`agentCarrier`/`parentAgentOptionsForDelegation` 删除）；`workflow`/`ralph` 工具族移除；`tool-exec-host`→`exec-host-policy` + 会话级允许主机列表（`HOST_NOT_ALLOWED`）；Workspace/Schedule 存储域 v3；Agent 工厂 `start()` + `agent/request-finish`；新 `@deepseek-ai/dsh-auxiliary-model` + `ctx.auxiliaryModel`；`agent-tool-presentation` 退役；缝 140→141、槽 152→160、持久化 65→66（5 SHA 换值）、primitives +4、DOM 锚 → 578/629/861/866、包 452→450；**§二十 = 0.4.0-rc.2 维护车**（POSIX 新建文本文件默认 `0644`，其余 14 面零事实 diff） |
| **[v0.4.1-migration.md](v0.4.1-migration.md)** | **0.4.1 线迁移总览（a1 开线 + a2 线内维护）** | **作者面向断裂回归**（3996 files / +64766 / −27442，17 篇指南）：槽 161→163（+`permission.confirmation.content`、+`tool.call.annotation`）、primitives +5（`DisclosureAccessoryProvider` 等）、缝 147→149（+`cuaTools`、+`deepseekAccountNotifications`）、包 457→460（+`deepseek-account-notifications`/`tool-cua`/`shell-local`）、指南 336→353；Cordis **4.3.1-alpha.1** fiber 生命周期换代（`CordisError`→`FiberError`、`INACTIVE_EFFECT`→`NOT_LIVE`/`DISPOSED`、`fiber.uid`→`fiber.id`、`assertActive`→`assertLive`、`runtime.fibers` 变 Set、bail 遇 `false` 即停、signal 同步 abort）；`agentPresets.recompose`→`select`；原生 CUA 需 preset 显式挂 `@deepseek-ai/dsh-tool-cua`；默认 `ptc` + 移除 Creator；`writeText`/`writeBytes` 第三参必填 `FsWriteOptions`；`SessionSnapshot.pendingSubmissions`→`inbox`、`admittingInputs` 必填；本地 shell 共享 peer `dsh-shell-local`；DeepSeek 账号服务收敛（`accountNotifications`）；Auto 按 response 整体 review；浏览器二进制 `Blob`；pi-ai 1.12 目录收缩；`SourceErrorCode` 去 `SOURCE_DISPOSAL_FAILED`；侧栏文本预览需 Code viewer；安装目录内 workspace 新错 `workspace/installation-directory`。闸门 blob 第 23 连续、会话格式 4、区间上界 `<0.5.0-0` 保持。**a2 段（§十七，2027-01-02 登记）**：首个官方永久删除 API `IWorkspaces.deleteSession`（+ `capabilities.sessionDelete` / `deletingSessionIds`，实现者/替身 TS 拒收直至补齐）、primitives 229→232（WebBlock 图片预览族，加性）、包 460→461（+`dsh-file-lock`）、指南 353→365（Cordis `4.3.1-alpha.3` 八篇族 / `api-session/removed` 语义 / MCP instructions 截断 / web_search 图搜）；闸门第 24 连续 |
> **2026-12-13 增补 §十八/§十九**：0.3.0-rc.1 线内收口车（`bb6cdc38265d`，21 commits / 693 files / +3342 / −3647）——`client-ui-rewind` 整包撤场（`ctx.rewind` 缝 −1、包 445→444）、槽 +1 `activity.item.actions`、CUA 偏好族补齐（`blockAnimations`/`animationsAvailable`/`cuaAnimationPreference`）、vendor 18 包只改版本串（cordis 转正 `4.2.0`）。**闸门/会话格式/Node 地板/工具目录/primitives/persistence 全零 diff——代码面零动作车**；唯一要动的声明面是给 `next` 通道补 `0.3.0-rc.1` 枚举行。 |
| **[computer-use-skill-changes.md](computer-use-skill-changes.md)** | **官方 Computer Use（CUA）skill 变化（0.2.2-rc.5 → 0.2.3-alpha.4）** | 模型侧「技能」= `guidance.ts` 系统提示段 `computer-use:dsh-cua` + `cua`/`cua_run_code` 工具面；四车逐版小计与 before/after；**a.1** 文本重写 + 工具面换代（windowId→string、截图→附件、emit→inspect、PTC 桥→cua_run_code、双轨暴露）；**a.3** AppInfo identity/launch/showDiff；**a.4** 四档打扰梯度 + 系统输入默认收紧 + `WINDOW_OBSCURED` + 五篇指南（应用授权 / macOS 多桌面·窗口遮挡 / 系统输入默认 / macOS 前台输入） |
| **[i18n-multilingual-guide.md](i18n-multilingual-guide.md) §9** | 多语言元数据补锚（2026-11-27 @0.2.3-alpha.2） | `locale/<lang>.json` 必须与 `en.json` **同目录**（否则抛 `must share the English locale directory`）；宿主实发 8 语（无 it/ko）vs 可切 2 语（zh/en）两口径 |
| **[v0.1.7-migration.md](v0.1.7-migration.md)** | **v0.1.7 迁移指南（可操作版）** | **设置席位 API 换代（`installSection` 删除 → `configure`）、peer 范围强制（`engines.dsh` 无效）、`settings.yaml` 移除、`patchReload` 移除、HMR 改名、会话 V4、本地化显示元数据** |
| **[v0.1.5-migration.md](v0.1.5-migration.md)** | **v0.1.5 迁移指南**（历史） | **Token/Permission/Inbox/Adapter 全面迁移**；其设置席位部分已被 v0.1.7 取代 |
| **[v0.1.5-migration-addendum.md](v0.1.5-migration-addendum.md)** | **v0.1.5 迁移补充（实战校准）** | **插件启动 await、firehose seed 盲区、设置席位单注册、peer 预发布陷阱、宿主 LLM 目录接缝** |
| **[settings-seat-017-recipes.md](settings-seat-017-recipes.md)** | **0.1.7 设置席位实证范式（perm-gate / better-sidebar 校准）** | **`settings.plugins.tab` 与 `settings.section` 两个已实机验证的注册范式、`configForms` 只写自己 entry 的硬约束、插件族共用入口设计、"pending waiting for service" 取证手册、dist-tag 发布纪律** |
| **[settings-seat-pinning.md](settings-seat-pinning.md)** | **设置席位 TDD 钉死规约（0.1.7 已重写）** | **0.1.7 席位表（`plugin.item` 已移除）+ `.volatile()` 字段声明 + `configure` 呈现策略 + seat-pin 契约测试；含 0.1.5/0.1.6 历史席位表供考古** |
| [upgrade-pitfalls.md](upgrade-pitfalls.md) | 升级适配陷阱（讨论区实证 + 源码实证） | 升级后排障：会话拒载、RPC 405、client combo 缓存；**§八 = 0.1.7 十类新陷阱（以静默失效为主）** |
| [settings-adaptation-common-patterns.md](settings-adaptation-common-patterns.md) | **0.1.7 设置面适配共性总结（六条共性 + 六步流程 + 防回归纪律）** | **0.1.7 设置面适配的总览入口与自查清单** |
| [client-ui-extension-seams.md](client-ui-extension-seams.md) | 客户端 UI 扩展接缝（源码实证） | 贡献自定义权限档位时的图标缺失、选中态文字回退、风险确认不触发 |
| **[plugin-install-and-client-seams.md](plugin-install-and-client-seams.md)** | **「装了但不显示」的四层注册链（源码实证）** | **包已放进 node_modules、profile 的 cordis.patch.yml 也写了 `- id:`，插件却毫无踪影且不报错：④ 层里最静默的是 `dsh.profile.bundles`（只有 `dsh plugin add` 会自动维护）——附 `--dump-config` 离线验证法与客户端 `__ModuleLoader__` 三条硬契约** |
| **[command-registration-audit/](command-registration-audit/)** | **客户端命令注册契约检查（案例复盘 + 检查工具）** | **`/` 菜单里命令集体消失、控制台 `contribution.description is not a function`：注册期零校验 → 候选期抛错 → source 级降级。含 L1 静态 + L2 沙箱双层检查器与 16 条自测** |
| **[electron-host-constraints-case.md](electron-host-constraints-case.md)** | **Electron 宿主限制的成因分层（案例版，源：prime-memory）** | **插件在 Desktop 里以奇怪方式崩 / 装不上 / 依赖不跑：先分因（库机制 / 运行时 / 宿主装配），再开药。含 macOS SIGTRAP、asar 内原生模块、ABI、desktop profile 独占、`pluginDependencies` 装≠跑，以及三项「本机不可终判」项** |
| **[wpm-cua-alignment-case.md](wpm-cua-alignment-case.md)** | **wpm（Windows MCP）对照官方 CUA skill 的差距回顾** | **把 CUA 0.2.3 线的四档打扰梯度 / 派发≠完成 / 系统输入 opt-in 三条逐条盖到 wpm 0.24.0：三档通道 + policy 天花板 + 值/状态双读回更强；缺的是遮挡（`WINDOW_OBSCURED`）、原语（按键组合/滚轮/拖拽）、程序模式、子代理围栏、逐应用同意。附 P1-P7 优先级与三条「不建议跟」** |
| **[session-subagent-tool-gating.md](session-subagent-tool-gating.md)** | **会话与子代理感知的工具入口门控（案例 + 处方 + 审计清单）** | **大工具面（≥10 工具）冷启动就吃掉上万 token / 一个会话解锁后别的会话和子代理全被连带拉起：把「是否进声明」做成 `(agent, session)→boolean`，用 `register({when})` 承接，`restrict({deny})` 只做兜底。含 `when` 抛错炸整轮、反注册封印让静态 deny 必抛、进程级活动状态致跨会话泄漏、子代理判 `delegationDepthOf` 而非 `agent/created.source`、PTC 内层派发实测缺口等 9 条陷阱与 16 项审计点** |
| **[ask-relay-host-compat.md](ask-relay-host-compat.md)** | **IM 桥接的审批 / 提问远程对接（七家横向对照）** | **`ctx.on` 探测式订阅在 cordis 上从根上不成立（`reflect.bind` 不校验 callable → 空对象当 listener 静默入链 → 派发期 `Function.prototype.apply` 炸在 prepend 首位，且一条 warn 都没有）；`{answers:[]}` 伪造兜底把「没人能答」变成「用户答了空」。含 dsh-Go / ds-harness-remote / telegram-channel / mobile-plugin / xmanrui dsh-im / dsh-im-connect / im-union 七家的注册姿态与兜底语义对照、双 provider 竞速范式、私有 AbortController 转发** |
| **[execution-scale-ledger-case.md](execution-scale-ledger-case.md)** | **执行资源规模控制六面（案例版，源：prime-memory #22）** | **要写「一次处理很多条 / 很长一段」的插件：分批/隔离/自愈/熔断/队列/留痕六面不变量、十行面间冲突裁决、八条被否决方案与实测口径** |
| **[i18n-multilingual-guide.md](i18n-multilingual-guide.md)** | **多语言适配（zh/en 内置 + ja/ko 第三语言）** | **插件要支持日语/韩语：字典拆分、`locale.register` 注册、`addLanguage` 语言包、HMR 回收与验证清单** |
| [submission-guide.md](submission-guide.md) | awesome-dsh-plugin 投稿 | 向市场提交插件的完整步骤 |
| [../source-analysis/v0.2.0-rc.1/15-creator-mode-guidance.md](../source-analysis/v0.2.0-rc.1/15-creator-mode-guidance.md) | 创造模式插件指引与 prompt 演进 | 官方创造模式（cordis preset）引导 agent 写插件的现行机制：#4745 prompt 精简（规则搬家对照表）、渐进式 skill 结构（references/ + templates/）、8192 字符阈值与验证清单 |

## 快速开始（文档阅读顺序）

1. **先看骨架**：[dsh-plugin-template/](dsh-plugin-template/) — 复制即用，包含所有标准文件
2. **配置兼容性**：参照 [compatibility-guide.md](compatibility-guide.md) 设置 `package.json` 的 `dsh` 字段 + peerDeps（**注意：DSH 不读 `dsh.plugin.json`，见下方「清单事实纠正」**）
3. **版本策略**：参照 [distribution-strategy.md](distribution-strategy.md) 规划双版本分发
4. **维护兼容分支**：兼容线落后于主线需要同步时，参照 [version-line-sync.md](version-line-sync.md)（先量成本再选做法；把差异声明化）
4.5. **v0.1.7 迁移**：参照 [v0.1.7-migration.md](v0.1.7-migration.md) 处理设置席位换代、peer 强制校验、`settings.yaml` 移除、`patchReload` 移除、HMR 改名与会话 V4；带设置面板的插件再对照 [settings-seat-017-recipes.md](settings-seat-017-recipes.md) 选范式（`settings.plugins.tab` 或 `settings.section`）并核对本轮实机坑
4.6. **v0.2.0 迁移（当前版本线）**：参照 [v0.2.0-migration.md](v0.2.0-migration.md) 扩 peer 范围（🔴 唯一必做）、复核 Schedule 三 id 引用与 `displayTitle` 空串；0.1.7 → 0.2.0 代码层预期零修改
5. **v0.1.5 迁移（历史）**：参照 [v0.1.5-migration.md](v0.1.5-migration.md) 完成 Token/Permission/Inbox/Adapter 适配，再用 [v0.1.5-migration-addendum.md](v0.1.5-migration-addendum.md) 复核正文未覆盖的实战项
5.5. **设置席位钉死**：带设置面板的插件按 [settings-seat-pinning.md](settings-seat-pinning.md) 做"单席位 + seat-pin 契约测试"（**0.1.7 席位表已重写**）
6. **升级排障**：升级后行为异常时查 [upgrade-pitfalls.md](upgrade-pitfalls.md)（**§八 = 0.1.7 新陷阱、§九 = 0.2.0 新陷阱** + 排障决策树）
6.5. **安装后没反应**：装了却看不到、又不报错时查 [plugin-install-and-client-seams.md](plugin-install-and-client-seams.md) —— 先 `dsh --profile <p> --dump-config` 确认 `dsh.profile.bundles` 这一层（手动安装最常漏它），再核客户端 `__ModuleLoader__` 契约
7. **做多语言**：要让插件的 ja/ko 文案跟随语言切换，参照 [i18n-multilingual-guide.md](i18n-multilingual-guide.md)
8. **发布市场**：参照 [submission-guide.md](submission-guide.md) 向 awesome-dsh-plugin 投稿
9. **注册命令后自检**：插件注册了 `/` 命令时，用 [command-registration-audit/](command-registration-audit/) 的工具扫一遍——`description` 必须是函数，写错会让**整个命令菜单**静默消失
10. **有重活 / 要跑 Desktop**：插件要加载原生模块、起子进程、调 LLM 批处理或做后台填充时，先读 [electron-host-constraints-case.md](electron-host-constraints-case.md) 与 [execution-scale-ledger-case.md](execution-scale-ledger-case.md)——这两篇是「崩得莫名其妙 / 功能静默为空 / 后台把前台卡住」的高频根因

## 核心概念

- **JS-based 插件**: `host/index.ts` + `client.ts` — 推荐方式
- **TS-based 插件**: 全 TypeScript 项目 — 需额外 `tsc` + `build-client.mjs` 构建
- **`package.json` 的 `dsh` 字段**: **DSH 唯一读取的插件清单**（`dsh.bundle.patch` / `dsh.profile.bundles` / `dsh.client` / `dsh.manifestVersion`）
- **`dsh.plugin.json`**: ⚠️ **DSH 运行时/启动器不读它**（见下方「清单事实纠正」）；本仓库模板仍附带该文件，属投稿侧约定
- **cordis.patch.yml**: cordis bundle patch，声明插件身份（纯 insert）
- **双版本分发**: 同一 npm 包名，不同版本号适配不同 DSH 版本范围
- **screenshots.json**: awesome-dsh-plugin 市场卡片展示图片清单

### ⚠️ 清单事实纠正（2026-09-25 实测）

实测命令：`git grep -l 'dsh\.plugin\.json' <tag>`，在 `dsh-v0.1.5-rc.2`、`dsh-v0.1.6-alpha.1`、`dsh-v0.1.7-rc.1` 三个 tag 上**命中均为 0**（全仓，含 `docs/`、`packages/`、`scripts/`、`apps/`、`website/`）。

| 结论 | 依据 |
|---|---|
| **DSH 不读 `dsh.plugin.json`** | 上游三版全仓零引用 |
| DSH 读取的是 **`package.json` 的 `dsh` 字段** | 官方 `docs/user/develop/basic/publish.md`：bundle manifest 声明 `dsh.bundle`，profile manifest 声明 `dsh.profile`；类型见 `packages/util/package-manifest/src/types.ts` 的 `DshManifest` |
| **版本校验读 `peerDependencies`，不是 `engines.dsh`，更不是 `dsh.plugin.json`** | `packages/boot/app-boot/src/plugin-compatibility.ts:61-88`；官方原文 `packages/boot/app-boot/README.md:52`「These checks use peer declarations, not `engines.dsh`」、`packages/util/package-manifest/README.md:93`「do not enforce `dsh.manifestVersion` or `engines.dsh`」 |

**因此**：`submission-guide.md` 中「`dsh.plugin.json → engines.dsh` 用于 DSH 运行时版本校验」的表述**不准确**（该文已就地加注）。把 `engines.dsh` 写对仍有文档/市场价值，但**准入效果来自 `peerDependencies`**。保留 `dsh.plugin.json` 不影响加载（多余文件不会报错），但**不要指望它产生任何运行时效果**。

## v0.1.5 适配重点

DSH v0.1.5 是第二次重大架构升级，插件开发者需要关注以下四个核心变更：

| 变更 | 影响级别 | 详情 |
|------|---------|------|
| Token Meter API 扩展 | 🟡 中 | `measure()` 新增，`TokenMeasurement` 结构化 |
| Permission Presets 统一服务 | 🟡 中 | `ctx.permissionPresets.set()` 替代 `setSandboxMode` |
| Inbox 从服务到投影 | 🔴 高 | `ctx.inbox` 移除，改为 `Agent.inbox` 投影 |
| LLM Adapter 扩展 | 🟢 低 | 4 个新方法，默认实现不强制 |
| **RPC 通道重构** | 🔴 高 | handle 通道 405 静默失效、/api interceptor 单槽——**改自持 webServer 路由**，见 [compatibility-guide.md §16A](compatibility-guide.md) 与 [upgrade-pitfalls.md §2.1](upgrade-pitfalls.md) |
| **webServer 调用方授权** | 🔴 高 | 走 RPC/HTTP 通道的插件入口须 `inject=[...,'webServer']`，缺失 = 宿主 fatal |
| **客户端服务注入纪律** | 🟡 中 | shell 常备服务（slots/locale/settingsScope）**声明式 inject**；仅可选服务懒取降级——懒取常备服务 = 激活竞态、设置入口全消失；声明可选服务 = 永久挂起。判别标准见 [settings-seat-pinning.md](settings-seat-pinning.md) |

> **快速上手**：[v0.1.5-migration.md](v0.1.5-migration.md) 提供了完整的迁移步骤、代码示例和检查清单。
> **RPC/HTTP 通道插件**：直接读 [compatibility-guide.md §16A](compatibility-guide.md)（实操级方案，2026-09-13 实战增补）。

## 投稿 Checklist 速查

投稿 awesome-dsh-plugin 前，确认以下要求全部满足：

- [ ] `dsh.bundle` manifest 在 `package.json` 中声明（B.2）
- [ ] `cordis.patch.yml` 存在且为纯 insert
- [ ] `@deepseek-ai/*` 声明为 `optional peerDependencies`（B.3）
- [ ] GitHub 仓库添加 `dsh-plugin` topic
- [ ] README 包含安装说明 + 版本兼容矩阵
- [ ] 仓库年龄 ≥ 1 天
- [ ] 有真实可运行代码（非占位仓）

详细步骤见 [submission-guide.md](submission-guide.md)。

## 与源码解析的关系

插件框架文档与 `source-analysis/` 中的模块详解互补：
- `source-analysis/` 侧重 DSH 内部架构和模块实现
- `plugin-framework/` 侧重外部插件开发者的使用接口

v0.1.5 的插件迁移深度指南参见：[source-analysis/v0.1.5-rc.2/plugin-migration-guide.md](../source-analysis/v0.1.5-rc.2/plugin-migration-guide.md)；v0.1.7 与 v0.2.0 的深度证据链分别参见 [source-analysis/v0.1.7-rc.1/plugin-migration-guide.md](../source-analysis/v0.1.7-rc.1/plugin-migration-guide.md) 与 [source-analysis/v0.2.0-rc.1/plugin-migration-guide.md](../source-analysis/v0.2.0-rc.1/plugin-migration-guide.md)

---

*文档生成时间：2026-09-12*
*数据源：`deepseek-ai/deepseek-harness` 仓库 `dsh-v0.1.5-alpha.1` ~ `dsh-v0.1.5-rc.2`*
*2026-09-29 更新：检出推进至 `dsh-v0.2.0-rc.1`（`4878cdabd8`）；新增 v0.2.0-migration.md、compatibility-guide §二十二、upgrade-pitfalls §九*
*2026-11-16 更新：0.2.2 线补档——新增 v0.2.1-migration.md（回溯补写）与 v0.2.2-migration.md（事故驱动：primitives 导出面删除实测边界 rc.2、CSS Anchor 迁移裁决、peer 四条写法纪律）；compatibility-guide 追加 §二十六*
*2026-11-27 更新：按 `dsh-v0.2.3-alpha.2`（`4b399c39a6d1`）复核——v0.2.3-migration.md 增「作者面向卡片索引」（与 `dsh-docs-deliverables-skill@0.2.1` 的 VD 卡 ID 对齐）并复核 npm 态未变（alpha.2 五日持稳）；i18n-multilingual-guide 增 §9（locale 同目录硬约束 + 宿主 8 语/可切 2 语两口径）*
*2026-12-17 更新：0.3.0-rc.2 CUA 转内置设置（`dsh-v0.3.0-rc.2`，`3c8592f541`，**`latest` 与 `next` 双指本版——稳定通道首次换到 0.3.0 预发布线**）——v0.3.0-migration 追加 §十九（CUA bundle 退役 + `ui-cua.enabled` + 包群迁址 + 槽 `plugins.item.control` + 迁移器四步 + 复核命令）；compatibility-guide 追加 §三十二（7 行接缝速查）；source-analysis 增 v0.3.0-rc.2 目录。**关键判据：闸门 blob 第 14 个连续 tag 未变、会话格式 4、Node 地板不变、持久化零事实变化（只去行号）；真正的断裂面是 `@deepseek-ai/dsh-cua-bundle` 退役与 `packages/experimental/cua*` 路径迁址，包名不变***
*2026-12-13 更新：0.3.0-rc.1 线内收口（`dsh-v0.3.0-rc.1`，`bb6cdc3826`，`next` 通道）——v0.3.0-migration 追加 §十八（代码面零动作车判定 + 复核命令）；compatibility-guide 追加 §三十一（6 行接缝速查）；source-analysis 增 v0.3.0-rc.1 目录与矩阵/速查各一行。**关键判据：闸门 blob 第 13 个连续 tag 未变，`SESSION_FORMAT_VERSION`=4、`engines.node` 不变——但 peer 上界仍须 `<0.4.0-0`***
*2026-12-11 更新：0.3.0 线开线（`dsh-v0.3.0-alpha.1`，`741a7ae1a5`，跨 minor 首车）——新增 v0.3.0-migration.md（执行宿主改名 + Session 状态层上移，17 节）；compatibility-guide 追加 §三十（14 行接缝速查）；source-analysis 增 v0.3.0-alpha.1 目录与矩阵/速查各一行。**关键判据：闸门 blob 第 12 个连续 tag 未变，但 peer 上界 `<0.3.0-0` 已不覆盖本车，须抬到 `<0.4.0-0`***
*2026-12-17 更新：0.3.0-rc.3 Computer Use 收口（`dsh-v0.3.0-rc.3`，`181d6850ad`，**`latest` 与 `next` 双指本版**）——v0.3.0-migration 追加 §二十（新缝 `ctx.appCastOverlays` + 新槽 `app-cast.overlay`、阻塞提问/审批的宿主级超时、**`ui-cua.enabled` 与 `offerSkill` 两个默认值翻转**、内置 `chat` preset 收紧工具面 + 复核命令）；compatibility-guide 追加 §三十三（12 行接缝速查）；source-analysis 增 v0.3.0-rc.3 目录，**并补上 rc.2 在版本矩阵与 Breaking 速查两表里漏登的行**。**关键判据：闸门 blob 第 15 个连续 tag 未变、会话格式 4、Node 地板值不变、持久化零 diff、详情页行号未漂；本车没有删除面，但两处默认值翻转会在升级瞬间静默改变行为***
*2026-12-18 更新：0.3.0-rc.4 bash `description` 执行期放宽（`dsh-v0.3.0-rc.4`，`22a53e17f6`，**`next` 通道；`latest` 仍 0.3.0-rc.3**）——v0.3.0-migration 追加 §二十一（模型 schema 仍必填 `description`、执行期/回放接受省略；终端卡模型按「结果 `meta.cwd` 是否绝对」识别省略 description 的 bash；+ 复核命令），原可复核命令节顺延为 §二十二；compatibility-guide 追加 §三十四（3 行接缝速查）；source-analysis 增 v0.3.0-rc.4 目录与矩阵/速查各一行。**关键判据：闸门 blob `2e4ca5736a77` 第 16 个连续 tag 未变、会话格式 4、Node 地板值不变、缝 140/槽 152/持久化/工具目录/指南 283 全零 diff、包结构 452→452；零必做车，仅直接构造 bash 参数或复刻终端卡识别的插件需读***
*2026-12-24 更新：0.3.0-rc.5 `pwsh` `description` 执行期放宽 + 终端卡识别收尾（`dsh-v0.3.0-rc.5`，`42235f1263`，**`next` 通道；`latest` 仍 0.3.0-rc.4；`alpha` 已指 0.4.0-alpha.1**）——v0.3.0-migration 追加 §二十二（模型 schema 仍必填 `description`、`pwsh` 执行期/回放接受省略；终端卡模型省略 description 时 `bash`/`pwsh` 都凭结果绝对 `meta.cwd` 认一次性命令；`isSpilledShellCall` 改名扩义为 `isStatuslessShellCall` 并新增「超时转后台」尾标识别；+ 复核命令），原可复核命令节顺延为 §二十三；compatibility-guide 追加 §三十五（4 行接缝速查）；source-analysis 增 v0.3.0-rc.5 目录与矩阵/速查各一行。**关键判据：闸门 blob `2e4ca5736a77` 第 17 个连续 tag 未变、会话格式 4、Node 地板值不变、缝 140/槽 152/持久化/工具目录/config-catalog/指南 283 全零 diff、包结构 452→452；零必做车，仅直接构造 pwsh 参数、复刻终端卡识别或深导入内部模块的插件需读***
*2026-12-24 更新：0.3.0-rc.5 `pwsh` `description` 执行期放宽 + 终端卡识别收尾（`dsh-v0.3.0-rc.5`，`42235f1263`，`next` 通道）——v0.3.0-migration 追加 §二十二、原可复核命令节顺延 §二十三；compatibility-guide 追加 §三十五；source-analysis 增 v0.3.0-rc.5。**同轮再登记 0.4.0-alpha.1 开线车（`dsh-v0.4.0-alpha.1`，`e018ed8b99`，`alpha` 通道）**——新增 v0.4.0-migration.md；compatibility-guide 追加 §三十六；source-analysis 增 v0.4.0-alpha.1。关键判据：跨 minor 后 `<0.4.0-0` 对 0.4.0-alpha.1 同样拒载，须 `<0.5.0-0`；缝 140→141、槽 152→160、event 65→66（5 SHA 换值）、包 452→450、指南 283→318（+36/−1）、vendor cordis 4.2.1→4.2.2-alpha.3 不再只是版本串；闸门 blob `2e4ca5736a77` 第 18 连续、会话格式 4、Node 地板值不变。*
*2026-12-27 更新：0.4.0 线三车一次登记（alpha.1 → **alpha.2** `22f5e5ba5f` → **alpha.3** `aea4633933` → **rc.1** `a27af8b272`）——`v0.4.0-migration.md` 追加 §十六（alpha.2 功能面大车：Timer `timer`→`std:timer` + `ctx.std.timer`、Forge 六子缝 + `findByHead` resolve `ForgeFailure`、`ctx.sessionSearch` 新缝 + 删 `session/search` → `sessionSearch`、PTC 收敛 `scoped-repl`、`ctx.agentLoop.create`→`ctx.agents.create`、Workspace Files `WorkspaceLocation`、`session-stop {sessionIds}`、subagent fork/team/client 拆包/CUA 预构建/compaction 触发公式；+15 指南）、§十七（alpha.3：LLM map 声明改 `@deepseek-ai/dsh-llm/types`、transcript 宽度变量指南本车落地、缝表 −`ctx.config` 但 API 仍在）、§十八（rc.1 零动作车：473 个 package.json 版本串 + 欢迎语文案 4 文件 + vendor 18 包转正 cordis 4.3.0、源码零改）、§十九（复核命令）；`compatibility-guide.md` 追加 §三十七（alpha.2，18 行接缝速查）/ §三十八（alpha.3）/ §三十九（rc.1）；`source-analysis/` 新增 `v0.4.0-alpha.2/`、`v0.4.0-alpha.3/`、`v0.4.0-rc.1/` 三个断代目录并补版本矩阵/速查各三行。**关键判据：闸门 blob `2e4ca5736a77` 第 19/20/21 个连续同 blob tag、会话格式 4、Node 地板值不变、上界保持 `<0.5.0-0`；alpha.2 缝 141→148（+6 Forge 子服务 + `sessionSearch`）、槽 160→161（+`conversation.input.reference.icon`）、event 66→66 但 11 个 SHA 换值、包 450→457（+7）、指南 318→333（+15）、vendor `*-alpha.4`；alpha.3 缝 148→147（−`ctx.config` 表行）、槽/持久化/primitives/errors/settings/locale/工具目录零 diff、指南 333→335（+2）、vendor 零 diff；rc.1 全部零事实 diff、指南 335、包 457→457、vendor 转正稳定版仅版本串。npm（2026-12-27 实测）：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、`next`=0.4.0-rc.1***


*2026-12-30 更新：0.4.0-rc.2（`29eacede0b`，`latest`+`next`）与 0.4.1-alpha.1（`c66d095128`，`alpha`）双车登记——v0.4.0-migration 追加 §二十（rc.2：POSIX 新建文本文件默认 0644，其余零事实 diff）；新增 v0.4.1-migration.md（a1：槽 +2、primitives +5、缝 +2、包 +3、指南 +17；Cordis 4.3.1-alpha.1 fiber 生命周期、writeText 必填 FsWriteOptions、SessionSnapshot.inbox、agentPresets.select、CUA preset opt-in、默认 ptc）；compatibility-guide 追加 §四十（rc.2）/ §四十一（a1）；source-analysis 新增 `v0.4.0-rc.2/`、`v0.4.1-alpha.1/` 两目录并补矩阵/速查行。**关键判据：闸门 blob `2e4ca5736a77` 第 22/23 连续、会话格式 4、Node 地板值不变、上界 `<0.5.0-0` 保持；rc.2 仅指南 +1；a1 槽 161→163、缝 147→149、primitives 224→229、包 457→460、指南 336→353、vendor 4.3.0→4.3.1-alpha.1 实改。npm（2026-12-30）：`latest`=`next`=0.4.0-rc.2、`alpha`=0.4.1-alpha.1。**
