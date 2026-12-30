# DSH 0.4.1-alpha.1 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.4.1-alpha.1`（commit `c66d0951286d8351e85186dc50d660ae2703ba4c`）；npm 发布时间 `2026-12-29T13:36:14.063Z`（= 2026-12-29 21:36:14 +08）
> **npm 状态（2026-12-30 实测，钉 `--registry=https://registry.npmjs.org`）**: `alpha` = **0.4.1-alpha.1**、`latest` = `next` = **0.4.0-rc.2**
> **性质**: **0.4.1 线开线车（rc.2 → 0.4.1-alpha.1，3996 files / +64766 / −27442）**——**作者面向断裂面回归**：槽 +2、primitives 导出 +5、缝 +2、包 +3、指南 **+17 篇**（全挂 `v0.4.1-alpha.1/`）。Cordis `4.3.0 → 4.3.1-alpha.1` 家族带 **fiber 生命周期 / bail 语义**换代（`FiberError`、`NOT_LIVE`/`DISPOSED`、`assertLive`、fiber signal 同步 abort）。
> **口径说明**: 本地 clone 是浅克隆、代理 git fetch 拉不到本 tag；本卡数字来自官方 codeload tarball（rc.2 / alpha.1）解包建成快照仓的 diff。文件级事实可信；commit 数不可考。

---

## 关键事实

| 面 | rc.2 → 0.4.1-alpha.1 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，第 **23** 个连续同 blob tag）；上界 `<0.5.0-0` 保持；枚举式 `engines.dsh` 补 `0.4.1-alpha.1` |
| `SESSION_FORMAT_VERSION` | **保持 4**（`:93`，文件零 diff） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1`（blob-only） |
| 根 `package.json` `version` | `0.4.0-rc.2` → **`0.4.1-alpha.1`**（本车 476 个 `package.json` 变更，均 version 行） |
| `docs/capability-seams.md` | **+2 / −0**（147 → **149**）：`cuaTools`、`deepseekAccountNotifications` |
| `slot-catalog.ts` | **+2 / −0**（161 → **163**）：`permission.confirmation.content`、`tool.call.annotation` |
| `ui-primitives/src/client/index.ts` | **导出 +5 / −0**：`DisclosureAccessoryProvider`、`DisclosureAccessoryProviderProps`、`PermissionIconAutoReviewOffMedium`、`PermissionIconAutoReviewOffRegular`、`RiskConfirmationRemember` |
| 包结构 | **457 → 460（+3 / −0）**：`account/deepseek-account-notifications`、`computer-use/tool-cua`、`shell/shell-local` |
| `docs/upgrade-guide/` | **+17 / −0**（336 → **353**），全部挂 `v0.4.1-alpha.1/`；另有 2 篇既有指南的 zh/i18n 文件修改 |
| `docs/tool-catalog.md` | **变**（数据层镜像；工具目录行增量） |
| `settings` / `cordis-root` | blob 变、受监视事实未变（blob-only：设置核心 API 与 `ctx.root` 形态不动） |
| `errors` / `persistence` / `plugin-manager-dom` / `locale` / `skill-seam` | **零 diff**（错误码 54、event 66 SHAs 全不变、DOM 锚 578/629/861/866、locale 8 语、`ctx.skills` 不变） |
| vendor | **61 files / +266 / −223**：cordis `4.3.0 → 4.3.1-alpha.1`、cosmokit `1.11.0 → 1.11.1-alpha.1`、schemastery `3.21.0 → 3.21.1-alpha.1`、timer `1.4.0 → 1.4.1-alpha.1`、http `1.7.0 → 1.7.1-alpha.1`、loader `1.3.0 → 1.3.1-alpha.1`…（**这次不再只是版本串**：cordis src 带 fiber API 换代） |

---

## 核心变更（按 17 篇官方指南）

| # | 指南目录（`v0.4.1-alpha.1/`） | 变化与迁移 |
|---|---|---|
| 1 | `agent-preset-select` | Host 插件调用 `agentPresets.recompose` → 改用 **`agentPresets.select`**；不再暴露 recompose |
| 2 | `auto-review-response-review` | Auto 模式按**每个 response 整体**判定；denial 终局；仅在 review 失败后才问用户；移除 review 插件时 Session 移到 Workspace write |
| 3 | `browser-binary-results` | 浏览器侧 unary Remote 结果与文档预览内容的二进制从 `Uint8Array` 改 **`Blob`**；Host 侧仍返回 `Uint8Array` |
| 4 | `cordis-bail-result` | `ctx.bail()` / `ctx.serial()` 遇到 listener 返回 **`false`** 即 bail；**移除 `isBailed` 导出** |
| 5 | `cordis-fiber-error` | `CordisError` → **`FiberError`**；`INACTIVE_EFFECT` 拆成 **`NOT_LIVE`** / **`DISPOSED`**（`PENDING` 本 core 不发） |
| 6 | `cordis-fiber-liveness` | 弃用可空 `fiber.uid`（用 **`fiber.id`**）、弃用 `assertActive()`（用 **`assertLive()`**）；非 live fiber 注册抛 `NOT_LIVE`；`runtime.fibers` 变 **`Set`** |
| 7 | `cordis-fiber-signal` | live 时取得的 fiber signal 在进入 `UNLOADING` 时**同步 abort**（原延迟一个 microtask）；abort listener 不得改 fiber 状态 |
| 8 | `cua-preset-tools` | 原生 Computer use 改由 preset 显式挂 `@deepseek-ai/dsh-tool-cua` 才给工具/指令；Minimal 默认不再提供 `cua_run_code`，Chat/Minimal 省略该插件 |
| 9 | `deepseek-credential-sources` | `DeepSeekAccount` 去掉 `resolveRequestCredential`、`openChatHistoryExport` 与三个通知方法；浏览器通知改从 **`accountNotifications`** 命名空间读（新 Host 包服务） |
| 10 | `file-creation-mode` | `writeText`/`writeBytes` 第三参改为**必填 `FsWriteOptions`**（不再可选/裸 guard）；缺省或裸 guard 报 **`FS_INVALID_ARGUMENT`**；SSH helper/daemon 先拒不合规 peer |
| 11 | `inbox-admitting-projection` | `SessionSnapshot` 用对账后的 **`inbox`**（`InboxDisplay`）取代 `pendingSubmissions`；`ChatFlowOwnerProps` 增必填 **`admittingInputs`**；`SessionProjectionMap` 增 `admitting` 与 `inbox`；`PendingSubmissionPlacement` 去 `'transcript'` |
| 12 | `local-shell-providers` | `dsh-bash-local` / `dsh-pwsh-local` 需共享 peer **`@deepseek-ai/dsh-shell-local`**；executor 需 `dsh-timeout`/`dsh-error`；不再导出 `assertServiceableBashConfig`/`assertServiceablePwshConfig` |
| 13 | `pi-ai-1-12-model-catalog` | pi-ai 1.12.0 目录删 22 个 chat 模型、11 个模型降容量、1 个 OpenCode 模型变 text-only；缺失 entry 会在 `modelOverrides` 报错、拒新 override |
| 14 | `schedule-cleanup` | `SourceErrorCode` 移除 `SOURCE_DISPOSAL_FAILED`；controller/storage 清理失败由 Cordis 分别报 |
| 15 | `session-modes` | Web/Desktop/`sdk-preset`/headless 默认进入程序化工具调用（`ptc`）Agent Mode；移除内置 Creator preset |
| 16 | `sidebar-text-preview` | 普通文本/源码预览统一走 Code viewer；viewer 缺失/加载/挂载失败显示错误；移除内置 Plain text 选项 |
| 17 | `workspace-installation-directory` | `IWorkspaces` 增 `insideInstallationDirectory`（安装版 Windows desktop 设 `installationDirectory`）；`workspace/create` 与 `workspace/updateEnvironment` 拒绝安装目录内路径（新错误码 **`workspace/installation-directory`**），除非请求带 `acceptInstallationDirectory: true` |

---

## 行为对照（rc.2 / 0.4.1-alpha.1）

| 操作 | 0.4.0-rc.2 | 0.4.1-alpha.1 |
|---|---|---|
| Host 插件换 live Agent 的 preset | `agentPresets.recompose(...)` | **`agentPresets.select(...)`** |
| 取 fiber 身份 / 断言活性 | `fiber.uid` / `assertActive()` | **`fiber.id` / `assertLive()`** |
| 捕获 Cordis 生命周期错误 | `CordisError` / `INACTIVE_EFFECT` | **`FiberError` / `NOT_LIVE`、`DISPOSED`** |
| `writeText`/`writeBytes` 第三参 | 可选 | **必填 `FsWriteOptions`**（缺省 `FS_INVALID_ARGUMENT`） |
| 浏览器 unary Remote 二进制结果 | `Uint8Array` | **`Blob`** |
| `SessionSnapshot.pendingSubmissions` | 存在 | **改 `inbox`**（`InboxDisplay`）；`ChatFlowOwnerProps.admittingInputs` 必填 |
| 原生 CUA 工具 | 默认组合带 | **preset 显式挂 `@deepseek-ai/dsh-tool-cua`**；Minimal 默认无 `cua_run_code` |
| 新 Web/Desktop 会话默认工具调用模式 | 视 preset | **`ptc`**（程序化工具调用）；内置 Creator preset 移除 |

---

## 数据面速查

- **缝 147 → 149（+2）**：`cuaTools`、`deepseekAccountNotifications`
- **槽 161 → 163（+2）**：`permission.confirmation.content`、`tool.call.annotation`
- **primitives 导出 224 → 229（+5）**：`DisclosureAccessoryProvider`、`DisclosureAccessoryProviderProps`、`PermissionIconAutoReviewOffMedium`、`PermissionIconAutoReviewOffRegular`、`RiskConfirmationRemember`
- **包 457 → 460（+3）**：`deepseek-account-notifications`、`tool-cua`、`shell-local`
- **指南 336 → 353（+17）**；**工具目录 `docs/tool-catalog.md` 变**（数据层）
- **零 diff**：闸门 blob（第 23 连续）、会话格式 4、错误码、持久化 66、DOM 锚 578/629/861/866、locale、skill 缝、`engines.node` 值、`ctx.root` 形态
- **npm 2026-12-30**：`alpha`=0.4.1-alpha.1、`latest`=`next`=0.4.0-rc.2

---

## 未核实项（PENDING，不编数）

- 真机/端到端未实测：指南行为（Cordis fiber 语义、Auto 模式、CUA preset、session-modes 默认值）只做了指南文本 + 源文件 diff/grep 级核对。
- 本地无完整上游 git 历史，commit 数不可考；diffstat 来自 tarball 快照仓。
- `docs/tool-catalog.md` 增量只记为「变」，未逐行新旧对照（数据层镜像可选同步）。

---

## 复核命令

```bash
# 快照仓（tarball 构建）：<外置根>/_tmp-dsh-041/repo
R=dsh-v0.4.0-rc.2; T=dsh-v0.4.1-alpha.1
git -C $repo diff --shortstat $R $T                               # 3996 files / +64766 / -27442
git -C $repo show $T:docs/capability-seams.md | grep -cE '^\| .ctx'    # 149（$R: 147）
git -C $repo diff $R $T -- docs/capability-seams.md | grep '^+' | grep -E 'cuaTools|deepseekAccountNotifications'
git -C $repo show $T:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -c "^    key: '"   # 163
git -C $repo diff $R $T -- packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep '^+' | grep 'key:'
git -C $repo diff $R $T -- packages/client/ui-primitives/src/client/index.ts | grep '^+' | grep export
git -C $repo ls-tree -r --name-only $T -- docs/upgrade-guide | grep -c '/guide\.md$'   # 353（$R: 336）
git -C $repo ls-tree -r --name-only $T -- packages | grep -c '/package\.json$'         # 460（$R: 457）
git -C $repo diff --shortstat $R $T -- vendor/                     # 61 files / +266 / -223
git -C $repo rev-parse $T:packages/boot/app-boot/src/plugin-compatibility.ts   # 2e4ca5736a77…（第 23 连续）
git -C $repo show $T:packages/core/session/src/types.ts | grep -n 'export const SESSION_FORMAT_VERSION'  # :93 = 4
git -C $repo diff --shortstat $R $T -- vendor/cordis/              # cordis 4.3.0 → 4.3.1-alpha.1
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json   # 2026-12-30：alpha=0.4.1-alpha.1 / latest=next=0.4.0-rc.2
```

---

## 时间线

- `2026-12-29 21:36:14 +08` — npm 发布 `0.4.1-alpha.1`（commit `c66d095128`）
- `2026-12-30` — 本页建档（基线 `dsh-v0.4.0-rc.2`）；同日实测 npm：`alpha`=0.4.1-alpha.1、`latest`=`next`=0.4.0-rc.2
