# DSH 0.3.0-rc.5 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.3.0-rc.5`（`42235f1263a2e7bd2e07617d27f498dcbb77a261`，2026-12-23 14:40:44 +08，PR #11026 `worktree-release-dsh-0.3.0-rc.5`）
> **npm 状态（2026-12-24 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.4**、`next` = **0.3.0-rc.5**、`alpha` = **0.4.0-alpha.1**——本车只推 `next`；stable/next 仍是 rc.4，alpha 通道已由 `0.3.0-alpha.1` 前进到 0.4.0 线（另行登记，见 [v0.4.0-alpha.1](../v0.4.0-alpha.1/README.md)）
> **性质**: 0.3.0 线第六个 tag、**把 rc.4 的「`description` 执行期放宽」镜像到 `pwsh` 并补齐终端卡识别的收尾车**——模型面向的 `pwsh` schema 仍必填 `description`（`required: ['description','command']`），但**执行期与回放接受省略**；终端卡模型把「省略 `description` 时凭结果里记录的绝对 `meta.cwd` 认一次性命令」从仅 `bash` 扩到 **`bash` / `pwsh` 两者**，并把 spill 判据改名/扩为 `isStatuslessShellCall`，新增识别「前景命令超时后被转成后台 job」的尾标（这类结果留在通用行，**不推断退出码**）。
> **统计**: 472 files / +749 / −530，其中 **450 个 `package.json` 各 +1/−1、只改 `version` 行**（已逐文件核对）；非 `package.json` 文件 22 个（3 个源文件 + 9 个包 README/i18n + 8 个测试或 fixture + 2 个快照文件 + 1 个 e2e + 1 个 projcache）。**装载判据、会话格式、Node 地板、工具目录、能力缝、槽目录、持久化、设置核心、locale、primitives、`ctx.root`、错误码、指南目录、包结构全部零 diff**。

---

## 关键事实

| 面 | rc.4 → 0.3.0-rc.5 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`，第 **17** 个连续同 blob tag） |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts` 零 diff，`:92`） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1`（`package.json` 只改 `version` 行——「文件变了但事实没变」，看值不看 blob） |
| `docs/capability-seams.md` | **零 diff**（缝仍 **140**） |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **零 diff**（槽仍 **152**） |
| 包结构 `packages/**/package.json` | **净 0**（**452 → 452**，全量口径含 fixture/template 的 `package.json`）：零新增 / 零删除 / 零重命名；450 个 `package.json` 的 diff 各为 1 增 1 删的 `version` 行 |
| `docs/upgrade-guide/` 主题 | **283 → 283（+0）**——本车**没有**新增官方指南 |
| `docs/config-catalog.md` | **零 diff**（无新配置面） |
| `docs/tool-catalog.md`、`docs/persistence-catalog.md` | **均零 diff** |
| `packages/client/ui-primitives/src/client/index.ts` | **零 diff**（导出名集合不变） |
| `packages/llm/llm/src/error.ts` | **零 diff**（错误码集合不变） |
| `packages/settings/settings/src/index.ts`、`packages/skill/skill/src/index.ts`、`vendor/cordis/src/` | **均零 diff**（vendor 版本串本车也未动） |
| 插件详情页 DOM 锚 `data-plugin-config` | **零 diff**（`PluginManagerPage.tsx` / `.module.css` 均未改，行号仍 `711 / 761 / 897 / 903`） |
| `packages/shell/tool-pwsh/src/index.ts` | **`description` 执行期改可选**（镜像 rc.4 的 bash）：`PwshToolArgs.description?: string`（`:85`，带注释「The model schema requires this label, but execution accepts its omission.」）；校验改 `args.description?.trim().length === 0`（`:142`，只在**传入**时拒空白）；内联 `presentCall` 在 `description === undefined` 时不写 `description`（前景卡）与 `content`（后台通用卡）（`:611`、`:617`）；`defineTool` 之后 `return { ...tool, parameters: { ...tool.parameters, required: ['description', 'command'] } }`（`:640`）把模型 `required` 补回 |
| `packages/client/ui-tool/src/client/tool/models/terminal-card-model.ts` | **三处改判据**：①省略 `description` 的一次性命令识别**不再限定 `name === 'bash'`**——`const oneShot = 'kind' in block && recordedAbsolutePath(block.meta, 'cwd') !== undefined`（`:214`），不满足仍 `persistent: true`（`:215`）；`shellCall` 只接受 `bash`/`pwsh`（`:201`）②新常量 `PROMOTED_MARKER = /(?:^|\n)\[still running after [^;\n]+ms; moved to background job [^\]\n]+\]$/`（`:255`）③`isSpilledShellCall` 改名并扩为 **`isStatuslessShellCall`**（`:264`）：输出**以** spill 通知或该转后台尾标**结尾**即无退出状态；`terminalCardModel` 对它返回 `null`（`:352`）走通用行 |
| `packages/client/ui-tool/src/client/tool/toolviews/bash-sample.tsx` | 只跟改导入名与注释：`isSpilledShellCall` → `isStatuslessShellCall`（`:12` 导入、`:63` 通用体判据）；**无行为新增** |
| `packages/client/ui-tool/src/client/index.ts` / `package.json` `exports` | **未改**——`terminalCardModel`/`isStatuslessShellCall` 等是 ui-tool **内部模块**导出（`src/client/tool/models/terminal-card-model.ts`），不在包根/`./client` 的公开导出清单里；改的是内部名与判据，不是公开 API 契约 |

---

## 核心变更

### 1. 🔴 `pwsh` 工具：模型 schema 仍必填 `description`，执行期接受省略（rc.4 `bash` 的镜像）

- **模型面向契约不变**：`ctx.tools.getAll()`/`ctx.tools.get('pwsh')` 里的 `pwsh` 参数 `required` 仍是 `['description', 'command']`，参数表仍先列 `description` 再列 `command`，`description` 的描述文本不变；工具描述仍要求模型先写描述。
- **执行/回放面向放宽**（`packages/shell/tool-pwsh/src/index.ts`）：
  - `interface PwshToolArgs { command: string; description?: string; ... }`（`:85`）；
  - `validatePwshArgs` 只在**传入** `description` 时拒空白（`args.description?.trim().length === 0` → `invalid description: expected a non-empty string`，`:142`）；`description: null` / 数字仍被 schema 拒（`"description" must be a string`）；缺 `command` 仍是 `missing required property "command"`；
  - 内联 `presentCall(args)`：**前景**终端卡在省略时不带 `description` 键（`{ card: 'terminal', title: args.command, ...(workdir? cwd) }`，`:617`）；**后台**通用卡在省略时不带 `content` 键（`:611`）；
  - **怎么做到的**：`const tool = defineTool({...})` 之后 `return { ...tool, parameters: { ...tool.parameters, required: ['description', 'command'] } }`（`:640`）——注释明写「Keep the model's required fields separate from the schema defineTool uses for execution and replay」；与 rc.4 bash 的 `:656` 是同一手法，别当 bug 改回去。
- 测试同步：`tools.spec.ts` 的原 schema 用例改为「requires description before command in the %s schema but runs without it」，新增不带 `description` 调 `pwsh` 执行成功、`presentCall` 返回 `{ card: 'terminal', title }`、`presentResult` 仍给 `{ card:'terminal', output:'ok', exitCode:0 }`，以及 `command` 缺失 / `description: null` / `description: 7` 的拒绝表；`integration.spec.ts` 的真实 pwsh 后台调用去掉 `description`；新增录制快照 `snapshots/session/pwsh-omitted-description/`（`snapshot.yml` + `session.v4.jsonl`）。

### 2. 🔴 终端卡模型：一次性命令识别扩到 `pwsh`；新增「转后台」尾标；spill 判据改名

`packages/client/ui-tool/src/client/tool/models/terminal-card-model.ts`（`shellCall` 只接 `bash` / `pwsh`，`:201`）：

| 输入 | rc.4 行为 | rc.5 行为 |
|---|---|---|
| `description` 省略的 **`bash`** 调用 | 结果 `meta.cwd` 绝对 → 一次性命令；否则持久 shell | 同（不变） |
| `description` 省略的 **`pwsh`** 调用，结果 `meta.cwd` 是绝对路径（如 `C:\\work`） | 仅 `name === 'bash'` 才认 → **持久 shell 通用行** | **一次性命令** → 终端卡：显示 cwd、输出、退出码；`presentCall` 无 `description` 键 |
| `description` 省略的后台 `pwsh`（结果带绝对 `cwd`） | 通用/持久行 | 一次性命令分支 → 后台 job 回执（`background: true`） |
| `description` 省略、结果无 `meta.cwd` 或为相对路径（`bash` / `pwsh` 同） | 持久 shell | 仍 `persistent: true` → 通用行，**不推断退出码** |
| `description` 传了但不是非空字符串（`null` / `''` / 空白） | 返回 `null` → 通用行 | 同（不变，`:210`） |
| 前台 `bash` / `pwsh` 结果**以** `[still running after <N>ms; moved to background job <jobId>]` **结尾**（前景命令超出 timeout 后被转成后台 job） | 可能被当普通终端卡结果解析，或当有退出码 | `isStatuslessShellCall` 为真 → `terminalCardModel` 返回 `null` → **可展开的通用行**：显示原始输入与截至此刻的输出，**没有终端卡、没有退出码、没有「完成」状态** |
| 输出里曾出现该尾标、但后面还有其他输出行（尾标不在末尾） | — | `PROMOTED_MARKER` 以 `$` 锚定，**不匹配** → 仍按终端卡解析 |
| 显式后台调用（`run_in_background: true`）的结果文本即使恰是同一句 | 后台回执 | `isStatuslessShellCall` 返回 false（`call.background` 时短路）→ 仍走后台 job 回执，不受新规则影响 |

- **改名**：`isSpilledShellCall(block)` → **`isStatuslessShellCall(block)`**（`:264`），语义从「只是 spill 预览」扩为「文本无法确立退出状态」：`hasSpillNotice(output) || PROMOTED_MARKER.test(output)`（`:271`）。`terminalCardModel` 的通用行短路改调新名（`:352`）。
- **注意方向**：`PROMOTED_MARKER` 匹配的是**尾标在输出末尾**；测试同时断言「尾标后面还有普通输出 → 仍解析出 exitCode 0」。正则字面量由 `tool-bash` / `tool-pwsh` 的 Host 渲染器拥有，这里是 UI 侧复刻；两处若改文案要同步。
- 测试同步：`terminal-card.client.spec.tsx` 的「recognizes a one-shot Bash result…」扩成 `it.each([['bash','/work'],['pwsh','C:\\work']])`，后台回执同样两工具参数化；新增「does not infer bash/pwsh exit status from a command moved to a background job」覆盖前景/嵌套 parentCallId、带与不带 description 的参数、三种尾标文本，以及「尾标后还有输出」与「显式后台」两个反例；新增 `pwsh` 无 description 的一次性结果渲染成终端卡（退出码 2）、`pwsh` 转后台结果无 `[data-terminal]` 且不显示 `terminal.done`、`BashRow` 转后台结果可展开为通用体的渲染断言。
- **公开面**：`isSpilledShellCall` 在 rc.4 也只是 `terminal-card-model.ts` 的导出；该模块未被 `packages/client/ui-tool/src/client/index.ts` 再导出（该入口只导出 `apply`/`inject` 与类型），包 `exports` 本车未改。因此这是**内部符号改名**，只影响绕过包入口、直接深导入 `@deepseek-ai/dsh-client-ui-tool/src/*`（或自建测试从源码路径 import）的代码。

### 3. 🟡 其余（对外插件零动作，但值得知道）

- **包 README 更新**：`packages/shell/tool-pwsh/README{,.zh}.md` 的「Running a command」段——schema 要求 `description` 并要求模型先写，执行期接受省略（`Execution accepts either order and also accepts an omitted description. A supplied description must be a nonblank string.`）；`packages/client/ui-tool/README{,.zh}.md`——「Terminal prompt labels」段改为「Bash or PowerShell 调用省略 `description` 时凭结果里的绝对 `cwd` 识别一次性命令」，并新增一句「前景 `bash`/`pwsh` 结果以超时转后台的尾标结尾 → 用可展开的通用输入/输出，结果不携带退出状态」；`packages/experimental/webworker-runtime/README{,.zh}.md` 的验收 fixture 描述同步。三组 `README.i18n.yaml` 同步。
- **预览 fixture / e2e 扩展**（`packages/experimental/webworker-runtime/tests/vfs-example-fixture.ts` 及生成的 `preview-showcase/session.v4.jsonl`、`session_projcache.json`，`tests/vfs-example-fixture.spec.ts`，`apps/web/tests/preview-boot.e2e.ts`）：`galleryCalls()` 新增 `preview-pwsh`（成功，无 description）、`preview-pwsh-failed`（退出码 3，无 description）、`preview-bash-promoted`（`sleep 600` + `timeoutMs: 1000`，结果尾标 `[still running after 1000ms; moved to background job bash-7]`）、`preview-pwsh-promoted`（`Start-Sleep 600` + `timeoutMs: 1000`，尾标 `pwsh-8`）；e2e 断言 `preview-pwsh-failed` 行内出现 `exit code 3`，`preview-bash-promoted` 行点击后显示尾标原文且 `[data-terminal]` 计数为 0。**均为宿主自带预览/测试数据**，不是插件模板。
- **版本行**：450 个 `package.json` 的 `version` 从 `0.3.0-rc.4` → `0.3.0-rc.5`（含根 `@deepseek-ai/dsh-root`、`@deepseek-ai/dsh-tool-pwsh`、`@deepseek-ai/dsh-client-ui-tool`、`@deepseek-ai/dsh-webworker-runtime`）。

---

## 行为对照（同一操作在 rc.4 / rc.5 的结果）

| 操作 | rc.4 | rc.5 |
|---|---|---|
| 模型按 schema 带 `description` 调 `pwsh` | 正常执行 + 终端卡 | 同（无变化） |
| 调用参数省略 `description` 调 `pwsh` | 执行期校验报 `missing required property "description"` | **执行通过**；前景卡无 `description` 键、后台卡无 `content` 键 |
| 传入 `description: ' '` / `null` / `7` | 空白串报错 / 类型错 | 仍被拒（空白串由 `validatePwshArgs`，`null`/数字由 schema 类型） |
| 渲染「无 description、结果 `meta.cwd` 为绝对路径（`C:\\work`）」的 `pwsh` 结果 | 通用行（仅 `bash` 被识别） | **终端卡**：显示 cwd、输出、退出码（失败时行内「退出码 N」） |
| 渲染「无 description、结果无绝对 `meta.cwd`」的 `pwsh` 结果 | 通用行 | **仍是通用行**（不推断退出码） |
| 渲染无 description、结果 `meta.cwd` 绝对路径的 `bash` 结果 | 终端卡 | 同（不变） |
| 渲染一个前景 `bash`/`pwsh` 结果，文本以 `[still running after 1000ms; moved to background job bash-7]` 结尾 | 无此专用判定（可能按末尾 `[exit code: …]` 解析结果） | **通用行**：可展开原始输入与已得输出，无 `[data-terminal]`、无完成状态、不推断退出码 |
| 同一尾标后面还有普通输出行 | — | 不匹配 `PROMOTED_MARKER`，照常解析（测试期望 `exitCode: 0`） |
| 显式 `run_in_background: true` 的调用结果 | 后台 job 回执 | 同（`isStatuslessShellCall` 对显式后台调用短路返回 false） |
| 直接深导入 `isSpilledShellCall`（绕过包 `exports` 的 `./client` 入口） | 符号存在 | **符号已不存在** → 改名 `isStatuslessShellCall`（仅内部模块导出） |
| 枚举式 `engines.dsh` 清单 | 写到 `0.3.0-rc.4` | 需补 `0.3.0-rc.5` 一行；上界仍须 `<0.4.0-0` |

---

## 即时含义（对插件作者）

1. **本车对只走公开面儿的插件仍是「零必做」车**：没有删/改任何 `ctx.*` 缝、槽、Remote、错误码、配置字段、持久化事件；闸门、会话格式 Node 地板、primitives、设置核心、`ctx.root`、工具目录、指南全部零 diff。
2. **Windows 侧插件作者最该读一眼「`pwsh` 现在和 `bash` 一样」**：自己直接构造/调用 `pwsh` 参数（不经模型 schema）的回放器、脚本、测试可以省 `description`；模型看到的 `pwsh` schema 仍必填；`presentCall` 省略时是**缺键**而非空串/空数组。若你的插件在 Windows 上对 `pwsh` 结果做终端卡样式渲染或断言它一定是通用行，现在无 description + 绝对 cwd 会渲染成终端卡（`VD-030-030-25` / `-02`）。
3. **「超时转后台」的结果不该有退出码**：若你的自定义 UI 自己复刻了 shell 行渲染，遇到以 `[still running after …ms; moved to background job …]` 结尾的前景结果要留在通用行、不推断退出码；显式后台调用照旧（`VD-030-030-26`）。
4. **内部符号改名只影响深导入者**：`isSpilledShellCall` → `isStatuslessShellCall` 在 `@deepseek-ai/dsh-client-ui-tool` 的 `src/client/tool/models/terminal-card-model.ts` 内部模块；包根/`./client` 导出面未改。按包名公开入口使用的插件零动作。
5. **npm 通道**：本车只推 `next`（`next`=0.3.0-rc.5，`latest`=0.3.0-rc.4，`alpha`=0.4.0-alpha.1，2026-12-24 实测）——**别把 next 当 latest**；`alpha` 标已不复指 0.3.0-alpha.1。

---

## 未核实项（PENDING，不编数）

- **未在真机 / 真实模型端到端上跑**「省略 `description` 调 `pwsh`」或「前景命令超时被转后台后在真实浏览器里展开」：只读到源码 diff、单测断言与 e2e 代码；本机未运行宿主测试套件。
- **未跑真实 `pwsh`**：`integration.spec.ts` 的 `describe.skipIf(!hasPwsh)` 在无 pwsh 的机器上会跳过；本机未执行。
- **浅克隆限制**：本仓是 `--depth=1` 浅拉，tag 间 diff 可用，但本车内部 commit 数（浅克隆下只有 1 个 merge 提交）与历史归属**不可考**，不写 commit 数。

---

## 复核命令（只留跑法模板，命令体不复制）

> 命令体的唯一真源是 `maintenance/skill-anchor-map.yaml` 的 `evidence`（rc.5 段 3 张卡）——跨仓直达 [skill-anchor-map.yaml](../../../dsh-docs-deliverables-skill/maintenance/skill-anchor-map.yaml)。本节只给跑法；数值结论的主位 见 `plugin-framework/v0.3.0-migration.md` §二十二 22.1。

```bash
cd <ws>/deepseek-harness
R=dsh-v0.3.0-rc.4      # 基线 tag
T=dsh-v0.3.0-rc.5      # 目标 tag（本页）
# 1) 定位：git tag --list 'dsh-v*' --sort=-v:refname | head -1
# 2) 取任一探针：把 anchor-map evidence 行里的裸 tag 换成 "$R" / "$T"，例：
git rev-parse "$T:packages/boot/app-boot/src/plugin-compatibility.ts"
# 3) 照 evidence 行尾注释核对期望（# 2e4ca5736a77 / # 452 / # 283 …）
```

---

## 时间线

- `2026-12-23 14:40:44 +08` — `dsh-v0.3.0-rc.5` tag（`42235f1263a2e7bd2e07617d27f498dcbb77a261`，PR #11026）
- `2026-12-24` — npm 实测：`latest` = `0.3.0-rc.4`、`next` = `0.3.0-rc.5`、`alpha` = `0.4.0-alpha.1`
- `2026-12-24` — 本页登记（第十四轮同步；基线 `dsh-v0.3.0-rc.4`，缺口先 rc.5 后 0.4.0-alpha.1 两车一并落）
- 车次体量（files / +− 行）不在此复述 → 见 `plugin-framework/v0.3.0-migration.md` §二十二 22.1
