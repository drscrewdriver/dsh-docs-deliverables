# DSH 0.2.2-rc.4 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.2-rc.4`（`3f321d32bfe3`，2026-11-17 21:30 +08，PR #8666）
> **npm 状态**: `next` = 0.2.2-rc.4（发布 2026-11-17T17:03Z）；`latest` 仍在 0.2.2-rc.1（**2026-11-19 复核：`latest` 已由 rc.1 上提至 rc.5**）；`alpha` 停 0.2.2-alpha.3
> **性质**: **单主题修复车**——DeepSeek 内容拒答从 `MALFORMED_RESPONSE` 独立成 `CONTENT_REFUSED`；契约面全零
> **统计**: 395 files changed, +579 / −429（vs rc.3）——其中 **380 个 package.json 版本行**（+380/−380），实质 **15 文件 / +199 −49**

---

## 关键事实

| 面 | rc.3 → rc.4 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，0.2.2 全线同一 blob） |
| `docs/capability-seams.md` | **零 diff**（`810ff60c1509`） |
| `docs/persistence-catalog.md` / schema | **零 diff**（`33d9aa439563`） |
| `slot-catalog.ts` / `docs/subsystems/slots.md` | **零 diff**（`617b47fe2f29`） |
| `SESSION_FORMAT_VERSION` | 保持 4（`packages/core/session/src/types.ts:90`） |
| `vendor/` / `pnpm-lock.yaml` | **零 diff** |
| 包结构 | **0 增 / 0 删 / 0 改名**（新增文件仅 1 个 session 快照目录） |
| `docs/upgrade-guide/` | **+1 篇**（143 → 144），目录 `v0.2.2-rc.3/deepseek-refusal-code/`（三语 + i18n 哈希） |
| `apps/desktop/src/` | **零 diff** |
| `packages/deliverables/` / `ui-deliverables/` | **零 diff**（仅版本行） |

**探针**（`git grep -l <pat> <tag> -- packages vendor apps` 文件数，rc.3 / rc.4 / rc.5 三 tag **逐列全等**）：
`installSettingsSection=0 · installSection=3 · settingsScope=0 · configForms=87 · prototype.volatile=1 · evaluatePluginCompatibility=11 · data-plugin-config=2 · settings.plugin.item=1 · plugins.row.config=14 · plugins.detail.section=9 · allow-version=9 · snapshotEvents=318 · engines.dsh=30 · locale/en.json=19`

---

## 实质改动（15 文件，三主题）

### 一、`CONTENT_REFUSED` 新错误码（唯一作者面向 breaking）

`packages/llm/llm/src/error.ts:24` 新增 `CONTENT_REFUSED: {}`，**不带 `retryChoice`**——因此既不在 `DEFAULT_RETRYABLE_CODES`（`retry-policy.ts:19` = `EMPTY_RESPONSE` / `RATE_LIMIT` / `SERVER` / `TIMEOUT` / `TRANSPORT`）里，也不会出现在重试策略的可选码清单中。

`packages/llm/llm-deepseek/src/translate.ts` 三处变更：

1. **新增 `refusal(details)` 工厂（:90-94）**：从 `message_delta.stop_details.explanation` 提取提供方说明（如被拦截的图片位置），拼进消息体。
2. **`stop_reason: "refusal"` 走专用分支（:152）**：此前落到 `stopReason()` 的 `default` 分支 → `malformed('unsupported stop reason refusal')` = **`MALFORMED_RESPONSE`**。
3. **先 `yield { type: 'usage' }` 再 throw（:157-160）**：拒答前已消耗的 token 照常计费，因此把终态 usage 发出去再失败；`usage.totalTokens` 的计算从 `message_stop` 分支上提到 else 分支开头。

**行为对照**：

| 观察点 | rc.3 及以前 | rc.4 起 |
|---|---|---|
| 错误码（LLM finish / `turn/end`） | `MALFORMED_RESPONSE` | **`CONTENT_REFUSED`** |
| 失败尝试是否产出 usage 块 | **否**（throw 在 yield 之前） | **是**（先 yield usage 再 throw） |
| 消息体 | `DeepSeek Messages stream: unsupported stop reason refusal` | `DeepSeek refused to answer under its content safety review[: <explanation>]` |
| 默认重试 | 不重试（`MALFORMED_RESPONSE` 有 `retryChoice` 但不在默认集合） | 不重试（无 `retryChoice`） |

### 二、Liveshare 隧道 worker 的 Electron Node 模式透传

`packages/experimental/liveshare/src/host/tunnel-worker.ts` 新增 `workerNodeModeEnv()`（:375-378）并在 spawn env 中展开（:88）：worker 跑 `process.execPath`，Desktop 壳下该二进制就是 Electron 本体——不继承 `ELECTRON_RUN_AS_NODE` 时 worker 会当 GUI 应用启动，被单实例锁在跑任何 worker 代码前杀掉。纯 Node Host 下该变量 undefined，不写入。

### 三、Liveshare 测试时钟相对化 + 新增拒答快照

- `tests/owner-credential-horizon.host.spec.ts`：`PAST` / `LIVE` 由硬编码 `2026-10-15` 改为相对 `Date.now()`（宿主按真实时钟比较有效期，硬编码会随时间腐烂）。
- `tests/tunnel-worker.spec.ts`：重构为 `observedWorkerEnvironment()` 辅助函数，新增断言 `nodeMode: process.env.ELECTRON_RUN_AS_NODE`。
- 新增 `snapshots/session/deepseek-content-refusal/`（`snapshot.yml` + `session.v4.jsonl`，authored 录制）：`turn/end` 的 `reason.error.code = "CONTENT_REFUSED"`，`assistant/attempt` 保留拒答前已流出的文本草稿。

---

## 对插件作者的即时含义

1. **按错误码分类 LLM 失败的插件需加 `CONTENT_REFUSED` 分支**（官方指南 `v0.2.2-rc.3/deepseek-refusal-code/` 明写）。把 `MALFORMED_RESPONSE` 当"协议违规"展示或告警的插件，现在会漏掉这一类；反之把拒答文案说成"格式错误"对用户是误导。
2. **token 统计类插件行为变化（无报错、静默）**：rc.3 前拒答尝试**没有** usage 块，rc.4 起**有**。按 `usage` 块累加计费的插件会开始统计到拒答轮的 token；按 `finish.kind === 'error'` 排除失败轮的插件不受影响。这是本车对自有插件（live-token-stats 类）唯一实质观察面变化。
3. **拒答不进模型历史**：README 明写 Web 会撤回已流式显示的回复、Session 存 `assistant/attempt`、模型历史不含该段。依赖"失败轮无内容"的历史投影插件无改动。
4. **装载判据零变化**：闸门 blob 全线同一，枚举式 `engines.dsh` 清单仍**必须**单列 `0.2.2-rc.4` 行（精确匹配），caret `^0.2.2-alpha.1` 天然命中。
5. **Liveshare 是 experimental 面**：worker 环境变量透传对第三方插件无接口暴露，仅影响直接 fork `TunnelWorker` 的用法（且 Desktop 下才触发）。

---

## 未核实项

1. `snapshots/session/deepseek-content-refusal/` 是否被 CI 的 replay 套件实际消费（未 grep 快照注册表）。
2. `stop_details.explanation` 在真实 DeepSeek 服务端的出现频率与文案形态（官方文档只给了 `refusal` 停止原因，样例来自单测构造）。
3. rc.4 未切 `latest`（仍 rc.1）的发布策略——延续 rc.2/rc.3 的"next 累积、latest 滞后"节奏。

---

## 复核命令

```bash
git fetch https://github.com/deepseek-ai/deepseek-harness.git tag dsh-v0.2.2-rc.4 --no-tags --depth=1

git diff --shortstat dsh-v0.2.2-rc.3 dsh-v0.2.2-rc.4                                  # 395 / +579 / -429
git diff --numstat dsh-v0.2.2-rc.3 dsh-v0.2.2-rc.4 | grep -vc 'package\.json$'        # 15 实质文件
git diff --numstat dsh-v0.2.2-rc.3 dsh-v0.2.2-rc.4 | grep -v 'package\.json$' \
  | awk '{a+=$1;b+=$2} END {print "+"a" -"b}'                                         # +199 / -49
git rev-parse dsh-v0.2.2-rc.3:packages/boot/app-boot/src/plugin-compatibility.ts \
              dsh-v0.2.2-rc.4:packages/boot/app-boot/src/plugin-compatibility.ts       # 同 blob 2e4ca5736a77
git diff --stat dsh-v0.2.2-rc.3 dsh-v0.2.2-rc.4 -- docs/capability-seams.md docs/persistence-catalog.md vendor/ pnpm-lock.yaml   # 全空
git diff dsh-v0.2.2-rc.3 dsh-v0.2.2-rc.4 -- packages/llm/llm/src/error.ts packages/llm/llm-deepseek/src/translate.ts
git ls-tree -r --name-only dsh-v0.2.2-rc.4 -- docs/upgrade-guide | grep -c 'guide\.md$'   # 144（rc.3 为 143）
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json          # next=0.2.2-rc.4, latest=0.2.2-rc.1
```

---

## 时间线定位

- 0.2.2 线：`alpha.2`（10-27）→ `alpha.3`（11-03）→ `rc.1`（11-04，现 `latest`）→ `rc.2`（11-12，大重构车）→ `rc.3`（11-13，小补丁车）→ **`rc.4`（11-17，本车）** → `rc.5`（11-18，搜索默认换代，见 [`../v0.2.2-rc.5/README.md`](../v0.2.2-rc.5/README.md)）。
- 本车是 0.2.2 线**首个带作者面向错误码语义变更**的补丁车，但**不碰装载闸门、不碰 slot、不碰持久化、不碰设置面**——与 0.2.1 线的 rc.5（reasoning body slot 换代）属同类"单点契约精化"。
