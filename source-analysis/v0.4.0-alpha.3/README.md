# DSH 0.4.0-alpha.3 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.4.0-alpha.3`（`aea4633933c8dbe57e6f1dec92d368e28f117ce4`，2026-12-26 22:19:40 +08，tag commit 标题 `Merge pull request #11249 from deepseek-harness/perf/focus-restyle-scope`）
> **npm 状态（2026-12-27 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.5**、`alpha` = **0.4.0-alpha.3**、`next` = **0.4.0-rc.1**
> **性质**: **0.4.0 线内第三车（alpha.2 → alpha.3）——类型面收口 + 内部性能/CSS 重构车**。对外契约几乎只剩一条官方指南：**LLM 类型声明合并改到 `@deepseek-ai/dsh-llm/types`**（不再 `declare module '@deepseek-ai/dsh-llm'`）；同时把列在 `v0.4.0-alpha.2/` 目录的 `transcript-width-variables` 指南在**本车**补落地（第 2 篇新增指南）。缝表 −`ctx.config`（只是 types-only 声明位置搬家，`ctx.config` 仍存在）；会话格式/槽/持久化/工具目录/primitives/错误码/设置核心/包结构/指南之外各面零事实 diff。**闸门 blob 仍 `2e4ca5736a77`（第 20 个连续同 blob tag），上界 `<0.5.0-0` 不动。**
> **统计**: 805 files / +5259 / −1902（`git diff --shortstat alpha.2 alpha.3`）。**包清单 457 → 457（0 增 0 删）**；指南 **333 → 335（+2 / −0）**；大量改动是 CSS token/样式、benchmark/fixture、tsconfig 与内部脚本。

---

## 关键事实

| 面 | alpha.2 → 0.4.0-alpha.3 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，第 **20** 个连续）；上界 `<0.5.0-0` 保持；枚举式 `engines.dsh` 补 `0.4.0-alpha.3` 一行 |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts:93`；该文件本次 blob 变，仅因 import 类型来源改 `/types`——`sync` 报 blob-only） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1` |
| 根 `package.json` `version` | `0.4.0-alpha.2` → **`0.4.0-alpha.3`** |
| `docs/capability-seams.md` | **缝 148 → 147（+0 / −1）**：移除表行 **`ctx.config`**（`service`，owner `client-config`）。⚠ **不是删 API**：`ctx.config` 的 `declare module '@deepseek-ai/cordis'` 声明从 `packages/client/config/src/types.ts` 挪到 `src/client/index.ts`，仍由 `client-modules` 提供只读 `SyncedConfigService`；只是它不再作为独立缝列在 seam 表（该行原本就注明 types-only） |
| `slot-catalog.ts` | **零 diff**（槽仍 **161**） |
| `docs/persistence-catalog.md` | **文件 blob 变（`74c2c01879`），事件/类型 SHA 全部不变**（66 event、11 个 alpha.2 新 SHA 保持）；`sync` 报 blob-only |
| `primitives` / `errors` / `settings` / `locale` / `plugin-manager-dom` | **零 diff**：导出 224、错误码 54、settings blob `0e6d232335c9`、DOM 锚仍 `578/629/861/866` |
| `packages/llm/llm/src/types.ts` | 类型再导出调整：import `@deepseek-ai/dsh-attachment/types`（不再包根），并从 `./index` 侧移出一批 type-only 再导出（`ContextFormed`、`SystemMessage`、`AssistantStreamRecord`、`LlmCallConfig` 等改由 `./types` 集中）；`./types` 子路径在 alpha.2 已存在，本车是**第一方包迁移 + 官方指南落地** |
| `docs/tool-catalog.md` | **零 diff**（工具包行 37） |
| `docs/upgrade-guide/` | **333 → 335（+2 / −0）**：`v0.4.0-alpha.2/transcript-width-variables`（挂上一版本目录、本车落地）+ `v0.4.0-alpha.3/llm-type-map-declarations` |
| 包结构 | **457 → 457（0 / 0）**；sync 窄口径 448 不变 |
| vendor | **零 diff**（仍 `*-alpha.4` 家族：cordis `4.2.2-alpha.4`、timer `1.3.2-alpha.4` …） |
| `skill-seam`（`packages/skill/skill/src/index.ts`） | **blob 变（`0cd81af599`）但仅一行 `declare module '@deepseek-ai/dsh-llm'` → `'@deepseek-ai/dsh-llm/types'`**；`ctx.skills` 注册面/API 无变（sync 报 fact 变因源码文本命中） |
| 非契约面 | `packages/client/modules/src/boot-graph.ts` 新内部模块（+99 行，`index.ts` 相应减 94 行）；`packages/client/ui-primitives/src/client/input-modality.ts` 新内部文件（**未进 index 导出面**）；`benchmarks/transcript-restyle-browser/*` 新增基准；内部闸 `scripts/verify-cordis-context-isolation.ts` 新增；`packages/feedback/command-feedback/src/categories.ts` 等内部调整——**均无公开插件契约动作** |

---

## 核心变更

### 1. 🔴 LLM 类型声明合并改到 `@deepseek-ai/dsh-llm/types`

官方指南 `docs/upgrade-guide/v0.4.0-alpha.3/llm-type-map-declarations/guide.md`。

- DSH 各包把自己的 `MessageSourceMap` 等类型声明合并进 **`@deepseek-ai/dsh-llm/types`**；此前用 `declare module '@deepseek-ai/dsh-llm'` 会把 Host-only 的 `ctx.llm` / `ctx.attachments` 声明带进浏览器代码。
- 影响的只有 TypeScript 插件的类型声明：`MessageSourceMap`、`ContentBlockMap`、`FinishReasonMap`、`ModelModalityMap` 四张 map 的 `declare module` 目标改为 `'@deepseek-ai/dsh-llm/types'`，接口体不变，并配 `import type {} from '@deepseek-ai/dsh-llm/types'`。**别在一个编译里同时保留两个模块名**——TS 可能在不报错的情况下丢掉一组声明，报错形态如 `Type '"my-plugin"' is not assignable to type 'MessageSource'`，是否触发取决于文件加载顺序。
- **仅类型检查变化**：消息内容、Session 日志、运行时导出不变，已编译插件无需重建即可运行。从 `@deepseek-ai/dsh-llm` 导入 `createUserMessage` 等函数（Host 代码）不用改。
- 第一方证据：`packages/llm/llm/src/types.ts`、`packages/core/tools/src/types.ts`、`packages/core/session/src/types.ts`、`packages/skill/skill/src/index.ts` 等多处 `declare module` 由包根改 `/types`。

### 2. 🟡 transcript 内容宽度变量在消息列被重置（指南挂 `v0.4.0-alpha.2/` 目录、**本车落地**）

官方指南 `docs/upgrade-guide/v0.4.0-alpha.2/transcript-width-variables/guide.md`。

- Chat transcript 的消息列现在对自身内容**重置** `--dsh-chat-content-width` 与 `--dsh-composer-card-max-width`（每次窗口/侧栏/宽度手柄变化不再重排整条 transcript 的性能代价）。在 `conversation.chat.node` 或消息列内其他槽的渲染器里 `var()` 取 fallback，无 fallback 的声明被丢弃。
- 迁移：`var(--dsh-chat-content-width)` → **`100%`**；跟随用户气泡的 cap（旧 `min(calc(var(--dsh-chat-content-width, 748px) * 0.702), 82%)`）→ **`min(var(--dsh-chat-bubble-max-width, calc(748px * 0.702)), 82%)`**；其它占比写百分比。
- **不受影响**：消息列之外——composer 与其 dock、hero、`conversation.chat.aside`、其它 View。

### 3. 🟡 `ctx.config` 从缝表移除（声明搬家，API 仍在）

- `packages/client/config/src/types.ts` 删 7 行 `declare module`，同一声明改到 `src/client/index.ts`（+15 行）；`packages/client/config` 包本身仍在，`@deepseek-ai/cordis` 的 `Context.config: SyncedConfigService` 仍存在并由 `client-modules` 提供。**无需改调用方**；只有按 `docs/capability-seams.md` 行数/清单做断言的工具要把 148 改 147。

### 4. ⚪ 其余（内部性能/CSS/基准，无公开契约动作）

- **Transcript restyle/focus-scope 性能线**：`packages/client/ui-conversation/src/client/skeleton/ConversationRoot.module.css`、`InputBar.tsx/.module.css`、`ui-workspace/.../WorkspaceBrowser.module.css`、`ui-chat/.../ChatView.module.css`、`focus.css` 等样式与组件微调；新增 `benchmarks/transcript-restyle-browser/`（measurement/baseline/observe 等）。
- **客户端模块图**：`packages/client/modules/src/boot-graph.ts` 新增、`index.ts` 收缩；新增 `scripts/verify-cordis-context-isolation.ts` 内部闸；`scripts/verify-css-selectors.ts` 扩展 + `css-selectors.baseline.json`；各包 `tsconfig.{host,client}.json` 调整。
- **其他**：`packages/feedback/command-feedback` 分类内部调整；`packages/compaction/compaction-basic/src/summarizer.ts` 小改（与 alpha.2 的压力触发换代配套）；`packages/typert/protocol/src/index.ts` 补 `ctx.typert` / `ctx.invocation` 类型声明（+14 行）；`packages/api/session-controller/src/types.ts` 小改；无新增/删除公开槽、工具或事件。

---

## 行为对照（alpha.2 / 0.4.0-alpha.3）

| 操作 | 0.4.0-alpha.2 | 0.4.0-alpha.3 |
|---|---|---|
| `declare module '@deepseek-ai/dsh-llm' { interface MessageSourceMap … }` | 可用（旧位置） | **应改为 `'@deepseek-ai/dsh-llm/types'`**；混用两模块名时可能静默丢类型，报 `Type '"my-plugin"' is not assignable to type 'MessageSource'` |
| 消息列内 `var(--dsh-chat-content-width)` | 可用 | **取 fallback / 声明被丢**；改 `100%` + `--dsh-chat-bubble-max-width` |
| `ctx.config`（读取 synced config） | 存在（列在 seam 表） | **仍存在**；seam 表不再列它（148→147） |
| `ctx.std.timer` / Forge 六子缝 / `ctx.sessionSearch` | 存在 | 不变 |
| 槽 `conversation.input.reference.icon` | 存在 | 不变（161） |
| `docs/persistence-catalog.md` 的 11 个新 SHA | alpha.2 新值 | **不变** |

---

## 数据面速查

- **缝 148 → 147（−1）**：仅表行 `ctx.config` 移除（非 API 删除）。
- **槽 161（不变）**；**持久化 66 event（SHA 全不变）**；**primitives / errors / settings / locale / 工具目录 / DOM 行号** 零 diff。
- **包 457 → 457（0 / 0）**；**指南 333 → 335（+2）**；**vendor 零 diff**（cordis `4.2.2-alpha.4`）。
- **npm（2026-12-27 实测）**：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、`next`=0.4.0-rc.1。

---

## 未核实项（PENDING，不编数）

- 真机/端到端行为未实测（LLM `/types` 合并后浏览器编译、transcript 宽度在真实渲染下的表现、内部性能基准收益）。结论来自 tag 间 diff、源码文本与 2 篇官方指南。
- 浅克隆逐 tag：alpha.2↔alpha.3 tag 间 diff 可用，**本车内部 commit 数不可考**。
- 大量 CSS/benchmark 改动只作主题归纳，未逐文件析成卡；`boot-graph.ts` / `scripts/verify-cordis-context-isolation.ts` 等内部实现未深读。

---

## 复核命令

```bash
R=dsh-v0.4.0-alpha.2; T=dsh-v0.4.0-alpha.3
git -C $repo rev-parse $T                                      # aea4633933c8dbe57e6f1dec92d368e28f117ce4
git -C $repo diff --shortstat $R $T                            # 805 files / +5259 / -1902
git -C $repo show $T:packages/boot/app-boot/src/plugin-compatibility.ts | sha256sum   # 2e4ca5736a77…（第 20 个连续）
git -C $repo show $T:packages/core/session/src/types.ts | grep -n 'SESSION_FORMAT_VERSION ='   # :93 = 4
git -C $repo show $T:docs/capability-seams.md | grep -cE '^\| .ctx'      # 147（$R: 148；$R 有 ctx.config 行）
git -C $repo show $T:docs/capability-seams.md | grep -c 'ctx.config'     # 0
git -C $repo show $T:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -c "^    key: '"   # 161
git -C $repo ls-tree -r --name-only $T -- docs/upgrade-guide | grep -c '/guide\.md$'   # 335（$R: 333）
git -C $repo ls-tree -r --name-only $T -- packages | grep -c '/package\.json$'         # 457
git -C $repo grep -l "declare module '@deepseek-ai/dsh-llm'" $T -- packages | wc -l    # 0（改用 '/types'）
```

---

## 时间线

- `2026-12-26 22:19:40 +08` — `dsh-v0.4.0-alpha.3` tag（`aea4633933`）
- `2026-12-27` — 本页建档（0.4.0 线第三车；基线 `dsh-v0.4.0-alpha.2`）
- `2026-12-27` — npm 实测：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、`next`=0.4.0-rc.1
