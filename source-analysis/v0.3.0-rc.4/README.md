# DSH 0.3.0-rc.4 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.3.0-rc.4`（`22a53e17f6b4c38096bfa655da76c46f2f9887b3`，2026-12-17 18:45:39 +08，PR #10727 `worktree-release-dsh-0.3.0-rc.4`）
> **npm 状态（2026-12-18 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.3**、`next` = **0.3.0-rc.4**、`alpha` = `0.3.0-alpha.1`——本车只推 `next`，稳定通道仍停在 rc.3（rc.3 时 `latest` 与 `next` 同指一版，本车起两者分开）
> **性质**: 0.3.0 线第五个 tag、**bash 工具 `description` 执行期放宽车**——模型面向 schema 仍把 `description` 列为必填（且排在 `command` 前），但**执行期与回放接受省略**；配套改终端卡模型对「省略 `description` 的 bash 调用」的识别（结果里记录了绝对 `cwd` 才算一次性命令，否则仍按持久 shell 的通用行处理）。实质只有 2 个源文件 + 2 个测试文件 + 2 组包 README（中英 + i18n）+ 1 个会话快照；**其余 450 个文件全是各包 `package.json` 的 `version` 行**。**装载判据、会话格式、Node 地板、工具目录、能力缝、槽目录、持久化、设置核心、locale、primitives、`ctx.root`、指南目录、包结构全部零 diff**。
> **统计**: 462 files / +526 / −488（其中 450 个 `package.json` 各 +1/−1，只改 `version` 行；非 `package.json` 文件 12 个）。不要用文件数判「这车很大」。

---

## 关键事实

| 面 | rc.3 → 0.3.0-rc.4 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`，第 **16** 个连续同 blob tag） |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts` 零 diff） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1`（`package.json` 只改 `version` 行——「文件变了但事实没变」，看值不看 blob） |
| `docs/capability-seams.md` | **零 diff**（缝仍 **140**） |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **零 diff**（槽仍 **152**） |
| 包结构 `packages/**/package.json` | **净 0**（**452 → 452**）：零新增 / 零删除 / 零重命名；450 个 `package.json` 的 diff 各为 1 增 1 删的 `version` 行 |
| `docs/upgrade-guide/` 主题 | **283 → 283（+0）**——本车**没有**新增官方指南 |
| `docs/config-catalog.md` | **零 diff** |
| `docs/tool-catalog.md`、`docs/persistence-catalog.md` | **均零 diff** |
| `packages/client/ui-primitives/src/client/index.ts` | **零 diff**（导出名集合不变） |
| `packages/llm/llm/src/error.ts` | **零 diff**（错误码集合不变） |
| `packages/settings/settings/src/index.ts`、`packages/skill/skill/src/index.ts`、`vendor/cordis/src/context.ts` | **均零 diff**（设置核心 / 技能缝 / `ctx.root` 形态不变；vendor 版本串本车也未动） |
| 插件详情页 DOM 锚 `data-plugin-config` | **零 diff**（`PluginManagerPage.tsx` / `.module.css` 均未改，行号仍 `711 / 761 / 897 / 903`） |
| `packages/shell/tool-bash/src/index.ts` | **`description` 执行期改可选**：`BashToolArgs.description?: string`（`:73`）；校验改 `args.description?.trim().length === 0`（`:115`，只在**传入**时拒空白）；`presentBashCall` 接收完整 `BashToolArgs` 并在 `description === undefined` 时不写 `description`/`content`（`:149`、`:162`）；`defineTool` 之后把模型 schema 的 `required` 单独补回 `['description', 'command']`（`:656`） |
| `packages/client/ui-tool/src/client/tool/models/terminal-card-model.ts` | **shell 调用识别改签名 + 改判据**：`shellCall(block, { name, args })`（`:200`）；传入但非字符串/空白的 `description` → 返回 `null`（`:210`，退回通用行）；省略 `description` 时**只有** `name === 'bash'` 且结果 `meta.cwd` 是绝对路径才算一次性命令（`:214`），否则 `persistent: true`（`:215`） |
| `snapshots/session/bash-tool-turn/session.v4.jsonl` | 快照里的 `bash` 调用去掉 `description`（调用参数与 `tool/call` 事件同步）——证明执行期与回放接受省略；`meta.cwd` 仍记录 |

---

## 核心变更

### 1. 🔴 `bash` 工具：模型 schema 仍必填 `description`，执行期接受省略

- **模型面向契约不变**：`ctx.tools.getAll()` 里的 `bash` 参数 `required` 仍是 `['description', 'command']`（顺序也不变），工具描述仍写 "Provide `description` before `command` in the arguments."——模型看到的 schema 与 rc.3 相同。
- **执行/回放面向放宽**（`packages/shell/tool-bash/src/index.ts`）：
  - `BashToolArgs.description?: string`（rc.4 `:73`）；
  - `validateCommandArgs` 只拒**传入了空/纯空白串**的 `description`（`args.description?.trim().length === 0`，`:115`）；`description` 为 `null`/数字等非字符串仍被 schema 拒（`"description" must be a string`）；`command` 缺省仍是 `missing required property "command"`；
  - `presentBashCall(args: BashToolArgs)`：**前景**卡在省略时不再带 `description`（返回 `{ card: 'terminal', title, ...(workdir) }`）；**后台**通用卡在省略时不再带 `content` 数组（返回 `{ card: 'generic', title, kind: 'execute', rawInput }`）。
- **怎么做到的**：`defineTool({...})` 返回的工具对象再把 `parameters.required` 补成 `['description', 'command']`（`:656`）——即 **模型 schema 与执行 schema 在这里有意分开**，别把它当 bug 改回去。
- 测试同步：`tools.spec.ts` 里原来 `{ command: 'x' }` 报 `missing required property "description"` 的用例改为 `{ command: 'x', description: null }` 报 `"description" must be a string`；新增「schema 仍要求但无 description 也能跑」「后台卡无 content」「缺 command 时 presentCall 返回 undefined」断言；`integration.spec.ts` 的后台 bash 调用直接省掉 `description`。

### 2. 🔴 终端卡模型：省略 `description` 的 bash 调用按「结果里有没有绝对 `cwd`」识别

`packages/client/ui-tool/src/client/tool/models/terminal-card-model.ts` 的 `shellCall` 改了两处：

| 输入 | rc.3 行为 | rc.4 行为 |
|---|---|---|
| `description` 省略（`undefined`）的 `bash` 调用 | 一律当**持久 shell**（`persistent: true`） | 仅当**结果块** `meta.cwd` 是绝对路径（`recordedAbsolutePath(block.meta, 'cwd') !== undefined`）才当**一次性命令**（可显示 cwd、输出、退出码）；否则仍 `persistent: true` 走通用行 |
| `description` 传了但不是非空字符串（`null` / 空白串） | 空白串走通用行；`null` 等未单独判 | **一律返回 `null`** → 退回通用行（不渲染终端卡） |
| `description` 正常的 `bash` / `pwsh` 调用 | 终端卡 | 同（无变化） |
| 省略 `description` 的**后台** `bash`（结果带绝对 `cwd`） | 通用/持久行 | 一次性命令分支 → 显示为后台 job 回执（`background: true`） |

- 语义：**「省略 `description`」本身不再等于「持久 shell」**——Bash 工具现在允许省略，但持久 shell 的调用也可能没有 `description`，所以用**结果里记录的绝对 `cwd`** 区分两者。没有这个记录就保守地留在通用行，**不要为它推断退出码**。
- 受影响的函数：`isBackgroundShellCall` / `isSettledPersistentShellCall` / `isSpilledShellCall` / `terminalCardModel` 都改为把整个 `block` 传进 `shellCall`。
- 测试同步：`terminal-card.client.spec.tsx` 新增「无 description 的一次性 Bash 结果凭 `meta.cwd` 识别（含非绝对 cwd → null）」「无 description 的后台 Bash 结果 = job 回执」；`description: null` / `' '` 进非法参数表；`BashRow` 的失败退出码用例扩成「有 description / 无 description」两行。

### 3. 🟡 其余（对外插件零动作，但值得知道）

- **包 README 更新**：`packages/shell/tool-bash/README{,.zh}.md` 改写「Running a command」段（说明执行期接受省略、传入必须非空白）；`packages/client/ui-tool/README{,.zh}.md` 的「Terminal prompt labels」段改写成「省略 description 时凭结果里的绝对 `cwd` 识别一次性命令，否则通用行」；两个 `README.i18n.yaml` 同步。
- **会话快照**：`snapshots/session/bash-tool-turn/session.v4.jsonl` 的 assistant 消息 / 流式 chunk / `tool/call` 三处同步去掉 `description` 字段——只是快照数据，不是持久化格式变化。
- **版本行**：450 个 `package.json` 的 `version` 从 `0.3.0-rc.3` → `0.3.0-rc.4`（含根 `@deepseek-ai/dsh-root`、`@deepseek-ai/dsh-tool-bash`、`@deepseek-ai/dsh-client-ui-tool`）。

---

## 行为对照（同一操作在 rc.3 / rc.4 的结果）

| 操作 | rc.3 | rc.4 |
|---|---|---|
| 模型按 schema 带 `description` 调 `bash` | 正常执行 + 终端卡 | 同（无变化） |
| 调用参数省略 `description` 调 `bash`（如回放旧日志/自写调用） | 执行期校验报 `missing required property "description"` | **执行通过**；前景卡无 description、后台卡无 content 文本 |
| 传入 `description: ' '` 或 `null` | 空白串报错 / `null` 类型错 | 仍被拒（空白串由 `validateCommandArgs`，`null` 由 schema 类型） |
| 渲染一个「无 description、结果 `meta.cwd` 是绝对路径」的 bash 结果 | 通用行（当持久 shell） | **终端卡**：显示 cwd、输出、退出码（失败时行内「退出码 N」） |
| 渲染一个「无 description、结果无 `meta.cwd`（或相对 cwd）」的 bash 结果 | 通用行 | **仍是通用行**（不推断退出码） |
| 渲染一个 `description: null` / 空白的 bash 调用 | 空白→通用行；`null` 未单独判 | 一律通用行 |
| 读 `presentCall({ command, run_in_background: true })` 的 `content` | 不存在该形状（缺 description 被拒） | **无 `content` 字段**（不是空数组） |
| 枚举式 `engines.dsh` 清单 | 写到 `0.3.0-rc.3` | 需补 `0.3.0-rc.4` 一行；上界仍须 `<0.4.0-0` |

---

## 即时含义（对插件作者）

1. **本车是「零必做」车**：没有删/改任何 `ctx.*` 缝、槽、Remote、错误码、配置字段、持久化事件；闸门、会话格式、Node 地板、primitives、设置核心、`ctx.root`、工具目录、指南全部零 diff。
2. **唯一需要读一眼的**：自己**直接构造/调用 `bash` 工具参数**（不经模型 schema）的代码，或**复刻了终端卡 `shellCall` 识别逻辑**的自定义 UI/测试——前者可以省 `description` 了，后者要跟上「结果绝对 cwd 才算一次性命令」的判据（`VD-030-030-22` / `-23`）。
3. **只走公开 `ctx.*`、只消费官方 `bash` 工具的插件**：零动作；枚举式 `engines.dsh` 清单补 `0.3.0-rc.4` 一行即可（caret / 有界区间免动，但上界必须已是 `<0.4.0-0`）。
4. **npm 通道**：本车起 `latest`（`0.3.0-rc.3`）与 `next`（`0.3.0-rc.4`）分开——**别把 next 当 latest**。

---

## 未核实项（PENDING，不编数）

- **未在真机 / 真实模型端到端上跑**「模型省略 `description` 调用 `bash`」：只读到模型 schema 仍必填（`required` 顺序不变）与执行期/回放/快照/单测的接受路径；模型在缺必填字段时是否真的会发出来、宿主 agent loop 的 tool-call 校验层是否会先行拒绝，**本车未实测**。
- **未复跑宿主测试套件**：只读了 tag 间 diff 里的测试改动；`tools.spec.ts` / `terminal-card.client.spec.tsx` 的通过情况是 CI 口径，本机未跑。
- **未跑官方升级指南核对**：本车 `docs/upgrade-guide/` 零 diff（无新指南），故不存在「指南目录 ≠ 落地版本」的新例子。

---

## 复核命令（只留跑法模板，命令体不复制）

> 命令体的唯一真源是 `maintenance/skill-anchor-map.yaml` 的 `evidence`（rc.4 段 3 张卡）——跨仓直达 [skill-anchor-map.yaml](../../../dsh-docs-deliverables-skill/maintenance/skill-anchor-map.yaml)。本节只给跑法：**不复制任何带裸 tag 的命令体**；数值结论的主位 见 `plugin-framework/v0.3.0-migration.md` §二十一 21.1。

```bash
cd <ws>/deepseek-harness
R=dsh-v0.3.0-rc.3      # 基线 tag
T=dsh-v0.3.0-rc.4      # 目标 tag（本页）
# 1) 定位：git tag --list 'dsh-v*' --sort=-v:refname | head -1
# 2) 取任一探针：把 anchor-map evidence 行里的裸 tag 换成 "$R" / "$T"，例：
git rev-parse "$T:packages/boot/app-boot/src/plugin-compatibility.ts"
# 3) 照 evidence 行尾注释核对期望（# 2e4ca5736a77 / # 452 / # 283 …）
```

---

## 时间线

- `2026-12-17 18:45:39 +08` — `dsh-v0.3.0-rc.4` tag（`22a53e17f6b4c38096bfa655da76c46f2f9887b3`，PR #10727）
- `2026-12-18` — npm 实测：`latest` = `0.3.0-rc.3`、`next` = `0.3.0-rc.4`、`alpha` = `0.3.0-alpha.1`
- `2026-12-18` — 本页登记（第十三轮同步；基线 `dsh-v0.3.0-rc.3`，缺口 1 个版本）
- 车次体量（commits / files / +− 行）不在此复述 → 见 `plugin-framework/v0.3.0-migration.md` §二十一 21.1
