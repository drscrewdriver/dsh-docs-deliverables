# DSH 0.2.2-rc.1 动态登记

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.2-rc.1`（`66491b05e3`，2026-11-04 15:54 +08，PR #7870）
> **发布日期**: npm `@deepseek-ai/dsh@0.2.2-rc.1` 2026-11-04T09:20Z；宿主 dist-tag **`latest`** 已从 0.2.1-rc.5 切换至本版，`next` 同指本版，`alpha` 停在 0.2.2-alpha.3
> **性质**: **纯版本 bump**（同 0.2.1-rc.1 模式）——387 个 package.json 版本行从 `0.2.2-alpha.3` 改 `0.2.2-rc.1`，零代码面变化
> **统计**: 387 files changed, +387 / −387（全部为 `"version": "0.2.2-alpha.3"` → `"version": "0.2.2-rc.1"`），非 package.json 文件 **0**

---

## 关键事实

| 面 | 状态 |
|---|---|
| 代码面 | **零变化**（仅版本号字符串 bump） |
| 兼容性闸门 | 零 diff（继承 a.3 = a.2 = rc.5 = rc.4 全程零变） |
| SESSION_FORMAT_VERSION | 保持 4 |
| slot-catalog / capability-seams / persistence / upgrade-guides | 零 diff |
| npm dist-tags | `latest`=0.2.2-rc.1、`next`=0.2.2-rc.1、`alpha`=0.2.2-alpha.3 |
| 0.2.1 线状态 | `latest` 已从 0.2.1-rc.5 让位——**0.2.2 线正式接掌稳定通道** |

## 对插件作者的即时含义

1. **功能面即 alpha.3**：rc.1 相对 a.3 零代码差异，对插件的全部含义见 `v0.2.2-alpha.3/README.md`（`fs-observation-policy` 默认关、SDK 命令系统、Schedule 重写、cordis loader 换代等）——本段不再重复。
2. **装载判定变化**：runtime 字符串从 `0.2.2-alpha.3` 变为 `0.2.2-rc.1`。同三元组预发布序 `alpha < rc`，caret `^0.2.2-alpha.1` 天然命中 rc.1；**枚举式 engines.dsh 清单必须单列 `0.2.2-rc.1` 行**，仅有 `0.2.2-alpha.3` 不够。
3. **latest 切换的装机含义**：新装/自动更新的宿主默认拉 `latest`=0.2.2-rc.1；已有 0.2.1 线宿主手动升级时 peer 判定行为不变（闸门逻辑自 a.4 起未动）。
4. **0.2.1-rc.5 不再是 latest**：旧插件只列到 `0.2.1-rc.5` 的 engines.dsh 枚举在新宿主 0.2.2-rc.1 上**仍会拒载**（精确匹配无 0.2.2 项）——这是设计行为，跟进 0.2.2 线需显式补枚举。

---

## Deliverables 族专项分析（0.2.0-rc.2 → 0.2.2-rc.1）

> 本节汇总 deliverables 包组（`packages/deliverables/*`、`packages/client/ui-deliverables`）在此区间的实质代码变更。

### 新包：`@deepseek-ai/dsh-deliverable-file-references`

- **引入时点**：`dsh-v0.2.2-alpha.2`（commit `c4b3b4f82e9`，2026-10-19）
- **职责**：从 tool-present 抽离的“文件链接与交付指导”系统提示段落，现在为独立插件，同时服务 Web 和 SDK 组合。注册 `ui:deliverable-file-references` section 在 `DELIVERABLE_FILE_REFERENCES` 排序位（first-party 9000）。
- **注入缝**：`ctx.systemPrompt`（仅需 `systemPrompt`，不需 `tools`/`fs`）
- **peerDeps**：`@deepseek-ai/cordis`、`@deepseek-ai/dsh-system-prompt`
- **配置字段**：无
- **与 tool-present 的关系**：tool-present 仍拥有 `present` 工具注册与事件发射；此包只拥有模型端“如何引用文件”的指导文本。两者可单独禁用。

### tool-present 变更

| 时间点 | 变更 | 影响 |
|---|---|---|
| `76d015b4840`/`17c8fc7076e` (2026-10-21) | 工具描述加“Hosts may show presented files only after your turn ends”时机引导；建议用户在轮结束前审阅时用链接而非 present | 模型行为提示变；不影响事件结构/schema |
| `dsh-v0.2.2-alpha.2` | inject 从 `ctx.tools, ctx.fs, ctx.sessionProjections` → `ctx.workingDirectory, ctx.tools, ctx.fs, ctx.agents` | 依赖面换：不再直接用 sessionProjections，改用 workingDirectory + agents |

### workspace-changes 变更

| 时间点 | 变更 | 影响 |
|---|---|---|
| `d678d8c78d4` (2026-10-15) | `mutationPath(name, args)` 从 `capture.ts` 移除；`TurnRecorder.capture()` 改为接收已解析绝对路径 `(path: string)` | apply_patch 可在工具执行前捕获多个路径；插件内部调用方 (`src/index.ts`) 现在从 fs resolve 后传入 |
| `dsh-v0.2.2-alpha.2` | peerDep 新增 `@deepseek-ai/dsh-fs`（运行期）| workspace-changes 现在依赖文件系统能力做路径解析 |
| “Patch calls” 段 | 官方文档新增段落：补丁调用用同一摘要/对比 API；Git 覆盖外路径的 move = 源删 + 目标增；停止的提交只贡献实际净变化 | 语义确定；对客户端渲染无破坏 |

### ui-deliverables (client) 变更

| 时间点 | 变更 | 影响 |
|---|---|---|
| `17c8fc7076e`+`76d015b4840` | `producedForClosing()` 去掉 `seq` 过滤；收尾回复后的写入仍包含在卡片中 | 客户端语义变：“轮内所有写入都显示”，不再截断 |
| 同上 | `presentedForClosing()` 去掉 `file.seq < owner.seq` 过滤 | 收尾后的 present 调用也显示交付卡片 |
| `1c34cd578b0` | `ProducedPath.seq` → `ProducedPath.argumentPath`；新增 `mutationResultPath(argumentPath, meta)` 从 tool result meta 解析绝对路径 | 规范化目标保留；内联引用解析更精确 |
| 同上 | `producedFileMentions()` 加 `operations` + `getFileTriggerProps` 参数；解析逻辑改为 Set + 歧义拒绝 | 支持显式 mutation argument 与 canonical target 双轴解析；右键菜单触发集成 |
| `dsh-v0.2.2-alpha.2` | 引入 `@deepseek-ai/dsh-util-workspace-path` (isAbsoluteWorkspacePath) | 新依赖 |

### 对自有插件的实际影响判定

1. **未直接触及契约面的变更**：deliverable-file-references 是新增插件，现有插件不依赖它；tool-present 的 inject 变更对普通插件无影响（它只影响该插件自身的装载组成）。
2. **可能触及客户端消费方的变更**：如果有插件读取 `DeliverablesTurnData` 或调用 `producedForClosing`/`presentedForClosing`，需注意 seq 参数的移除。此类型在 `@deepseek-ai/dsh-client-ui-deliverables` 导出的公开 API 中。
3. **“行内引用”逻辑变精确**：`producedFileMentions` 签名变化，如果有插件调用过此函数（低概率），需重新编译。
4. **workspace-changes 内部 API 变更** (`mutationPath` 移除) 是包内私有，不影响外部。

---

## 后继断代（往前行）

- **v0.2.2-rc.2（2026-11-11）**——大重构车。tool-present 将 `new Error(...)` 换为 `ToolArgsError` / `ToolContextUnavailableError` / `FsError('FS_NOT_REGULAR_FILE')`（事件 schema 不变）；capability-seams 8 面重排（officeKit/mcpManager/deepseekAccount降级/agent-team 迁家等）；**桌面 Host cookie 431 根因修复（removeLegacyHostCookies + welcome 契约改造）**——本行纠正先前将修归 rc.3 的误记。详见 [`../v0.2.2-rc.2/README.md`](../v0.2.2-rc.2/README.md)。
- **v0.2.2-rc.3（2026-11-13）**——小补丁车。deliverables 面零 diff，仅新实验服务 `ctx.deepseekChatImport` 进门。详见 [`../v0.2.2-rc.3/README.md`](../v0.2.2-rc.3/README.md)。

## 复核命令

```bash
git -c http.proxy=http://127.0.0.1:30987 -c https.proxy=http://127.0.0.1:30987 \
  fetch https://github.com:443/deepseek-ai/deepseek-harness.git tag dsh-v0.2.2-rc.1 --no-tags

git diff --shortstat dsh-v0.2.2-alpha.3 dsh-v0.2.2-rc.1          # 387 +387/-387
git diff --name-only dsh-v0.2.2-alpha.3 dsh-v0.2.2-rc.1 | grep -v package.json  # 空
git show dsh-v0.2.2-rc.1:package.json | grep '"version"'         # 0.2.2-rc.1
npm view @deepseek-ai/dsh dist-tags --json                        # latest=0.2.2-rc.1
```
