# wpm（Windows MCP）对照官方 CUA skill 的差距回顾（2026-12-07）

> **对照基准**：[computer-use-skill-changes.md](computer-use-skill-changes.md)（官方 CUA 0.2.2-rc.5 → 0.2.3-alpha.4 的技能文本 + 工具面变化）。
> **被审对象**：`dsh-windows-parallel-mcp` 0.24.0（工具 `wpm` 十一动作 + MCP stdio 形态 `wpm-mcp`），技能 `skills/wpm-desktop/SKILL.md`，契约 `src/schema/tools.json`，引擎 `src/engine/*.ps1`。
> **方法**：只对「模型可见面」（工具描述/技能文本/拒码/返回形状）与「安全默认」两类做逐条对照；不看内部实现美学。

---

## 一、结论先行

**官方 CUA 在 0.2.3 线补的三件事，wpm 有两件已经做得更严、一件半缺**：

| 官方这轮补的 | wpm 现状 | 判定 |
|---|---|---|
| 四档打扰梯度（系统输入 / 前台焦点 / 后台还原 / 不打扰） | 三档通道 message / uia / takeover，**实测了每档代价**，且 `policy` 天花板**代码强制**（readonly/quiet/balanced/full） | ✅ 对得上，且把梯度做成了可执行的预算而非文案 |
| 「动作只报派发证据，不证明完成」 | `effect=readback-verified` 仅当读回值等于预测值；window 的 minimize/restore/move/resize/topmost 全部 **读窗口自身状态**；`readbackMismatch` 作为数据而非失败 | ✅ **领先**（官方明确不做验证） |
| 系统输入要 opt-in、一次审批、子代理不可请求 | 四把锁：`policy:"full"` + `takeoverAllowed` + 调用带 `takeover:true` + `user_active` 空闲检查；`keyInject` 再叠 `keyInjectAllowed` | ⚠️ **更严但缺两件**：无「当轮问用户一次」的审批对话；**无子代理围栏**（官方明令子代理不能请求系统输入，wpm 未按 agent 粒度拒绝） |

另有两条官方新增、wpm 完全没有的能力面缺口：**遮挡语义**（`WINDOW_OBSCURED`）与**原语/程序模式**（`sendKeyEvent`/`toggleMouse`/`cua_run_code`）——详见 §三。

---

## 二、逐条对照

| 面 | 官方 CUA（a.4） | wpm 0.24.0 | 判定 |
|---|---|---|---|
| 打扰梯度的**表达** | 系统提示里 4 级编号 + `Use the least disruptive action` | SKILL §4 三档表 + 每档实测代价；工具描述里也写明「cheapest door」 | ✅ 等价，措辞可对齐 |
| 打扰梯度的**强制** | 仅文本 + profile 开关（`blockSystemInput`） | `policy` 天花板 + `requiresTier` 逐动作声明 + 超档即 `policy_denied` | ✅ 更强 |
| 派发 ≠ 完成 | 文本纪律：`Actions report dispatch evidence, not verified completion.` | 值读回（`effect=readback-verified`）+ 状态读回（`IsIconic`/rect/`WS_EX_TOPMOST`） | ✅ 更强 |
| 句柄不透明 | `windowId: string`（原 `number` 改） | `hwnd` 字符串 + `snapId`/`shotId` 句柄 | ✅ 一致 |
| 句柄**过期**语义 | `STALE_SNAPSHOT` / `SCREENSHOT_REQUIRED` / `WINDOW_CHANGED` 三个码 | **0.25.0 已对齐**：`stale_snapshot` / `stale_screenshot` 拆开（`stale_ref` 退役），另加 `window_changed` 做快照→动作之间的指纹比对 | ✅ **已接入（2026-12-07）** |
| 坐标契约 | 截图像素 + 千分比相对坐标（`screenshot-pixels`） | 三种矩形显式区分（窗口屏幕 rect / snapshot 客户区 rect / screenshot `screenRect`）+ `identity` 标志 + `space:"image"` 让引擎换算 | ✅ **Windows 场景更细**（`frameInset` 是 Win32 真实坑） |
| 截图交付 | `Image` 已存储附件，靠 `inspect(...)` 显示 | 结果直接带 `imageRef` + `shotId`，`space:"image"` 依赖它 | ✅ 等价（单工具形态不需要 inspect） |
| 应用身份 | `CuaAppInfo{ id, displayName, identity, isRunning, pid? }`，同 id 用 `identity` 消歧 | `windows` 行给 hwnd + pid + class + title + rect | ✅ 等价 |
| 应用同意 | `cua.getApp` **逐应用请求用户同意**，拒绝后不得绕过 | **0.25.0 已接入 `appConsentMode: off\|allowlist`**（默认 off 保现状）：allowlist 下写面动作只允许清单内 exe 或当前前台，识别不到 exe 一律拒 | ✅ **已接入（2026-12-07，默认仍 off）** |
| 系统输入审批 | 第一次显式系统输入**问用户**；批准/拒绝持续到会话结束；每次仍要传 `true`；子代理不可请求 | 设置勾选即长期生效；无询问；无子代理围栏 | ⚠️ 半缺 |
| 遮挡 | `WINDOW_OBSCURED`：点被别的窗口接收时拒绝，且禁止 activate 后原样重试 | **0.25.0 已接入 `window_obscured`**：`Test-WpmPointObscured` 用 `WindowFromPoint` 与目标 top-level 比对，**只在 L1/L2**（消息门与 UIA 元素路由不经过屏幕点，不做此判断），错误里点名遮挡者 hwnd/class 并给替代路径 | ✅ **已接入（2026-12-07）** |
| 原语 / 组合 | `sendKeyEvent`、`toggleMouse`、`mouseMove`、`scroll`、`drag` + 便利操作（click/typeText/pressKey）+ `getActionSchema` | **0.25.0 按级接入**：`key`（press/down/up + VK 表 + 修饰键）、`scroll`（WM_MOUSEWHEEL 优先，UIA Scroll 兜底）、`hover`、`drag`（消息门优先，否则真光标）、`mouse`（独立 `mouse-inject.ps1`）。`setValue`/`selectText` 仍不接（`type` 已覆盖语义） | ✅ **已接入（2026-12-07）** |
| 程序模式 | `cua_run_code`：跑 TS 程序，`cua` 全局跨调用持有 app/window 对象；非 preset Agent 只能走它 | **0.25.0 给了最小替代 `sequence`**（worker 内顺序执行，遇拒即停，回报 `completed[]`/`refusedAt`），**不是** TS 程序沙箱：仍无跨调用状态、无循环/分支 | ⚠️ **部分接入（2026-12-07）：只做批处理，不做程序面** |
| 按键注入 | 系统输入档统一 `useSystemInput` | `keyInput:"inject"` 仅在 takeover 档可开，`SendInput` 只允许键盘、每 8 字符/50ms 检查中断、前景断言 | ✅ 更窄更严 |
| 拒码 | 20+ 码，含 `USER_ACTIVE`、`DESKTOP_QUEUE_TIMEOUT`、`INPUT_GAP_TIMEOUT`、`WINDOW_UNAVAILABLE`、`HOVER_UNAVAILABLE`、`PASTE_NOT_CONSUMED` | 20 码，含 `user_active`、`engine_busy`、`worker_wedged`、`restore_failed`（**动作已执行**的显式表达）、`terminal_no_door`、`elevated_target` | ✅ 对得上且更可操作；缺遮挡/悬停/窗口消失三类 |
| 技能注入形态 | 全量文本进系统提示（≈117 行，常驻 token 成本） | 1 行提示段（点技能名 + 「点击报告≠验证」）+ 按需加载 127 行 SKILL | ✅ **token 更省**；风险是模型没加载技能就按窗口 rect 点（SKILL §6 第 1 坑） |
| 审计 | 无 | 追加式 JSONL（决策 + 长度，不含载荷） | ✅ 独有 |
| 提权 | helper 授权记录/协议换代 | `elevationHelper` + `elevated_target` 显式拒（UIPI 跨完整性边界 `ShowWindow` 会假成功，故先测目标等级） | ✅ 更严 |

---

## 三、差距清单（按该先做什么排）

### P1 · takeover 落点遮挡（官方 `WINDOW_OBSCURED` 的对应物）

> **状态：已接入（0.25.0，2026-12-07）。** `engine.ps1` 的 L1 路径在选门之后、任何原语之前调
> `Test-WpmPointObscured`：`WindowFromPoint` 解析到目标自身或其子窗口算「我们的」，否则 `window_obscured`
> 并带上 `coverHwnd`/`coverClass`。消息门与 UIA 元素路由**不做**这个判断（它们不经过屏幕点，
> 加了只会把半遮挡窗误判成不可用）。

现状：takeover 把真光标移到落点并点击；若落点被 Dock / 上层窗口 / 别的应用盖住，点击会如实落到**那个**窗口上，而调用方以为自己点的是目标。引擎已经会算 `ForegroundIsTarget`，加一步 `WindowFromPoint(落点)` 与目标 hwnd/子窗口比对即可，不一致返回新拒码 `window_obscured`（带遮挡者 hwnd/类名与替代做法），并像官方一样**禁止原样重试**。

### P2 · 缺原语：按键组合 / 滚轮 / 拖拽 / hover

> **状态：已接入（0.25.0，2026-12-07），按级别准入而不是一次全放开。** 六个动作各自声明
> `level`/`worstLevel`，级别不合就**拒**而不是降级。`mouse` 单独落在 `src/engine/mouse-inject.ps1`
> ——全仓唯一允许出现 `MOUSEEVENTF_*` 的文件，由 `check-no-cursor-control` 的结构闸强制。
> **仍未接**：`setValue` / `selectText`（`type` 已覆盖语义，单独立动作只会多一个要维护的面）。

`ctrl+s`、`Enter`、滚轮翻页、拖拽选词、拖动窗口这些高频动作，现在只能靠 `type`（纯文本）或让用户自己按。官方这轮把「便利操作 vs 原语操作」拆开并明确「复杂动作拆成原语序列」。建议：

- `pressKey`/`sendKeyEvent`（仅 takeover + `keyInjectAllowed`，复用现有 `input-inject.ps1` 的键盘通道）；
- `scroll`（message 档 `WM_MOUSEWHEEL` 优先，UIA 无则 takeover）；
- `drag`（takeover 专属，两段式 + 中途可中止）；
- hover（`mouseMove` 已有内部 `MouseMove` 语义？引擎有 hover 相关代码可查）。

### P3 · 无批处理/程序模式

> **状态：只做了批处理，程序面不跟（2026-12-07）。** `sequence` 在 worker 内顺序执行，级别 = 各步
> `worstLevel` 的最吵值，遇拒即停并回报 `completed[]` + `refusedAt`。**明确不做** `cua_run_code` 式的
> TS 程序面：本插件的定位是「低认知负载的小工具」，一个跨调用持有 app/window 对象的沙箱是另一种产品。

官方给非 preset Agent 的答案不是「多注册几个工具」，而是 `cua_run_code`（一个程序面）。wpm 的多步序列现在要 N 次工具调用，每步都有往返与快照开销。最小可行替代不是上 TS 沙箱，而是**一个 `sequence` 动作**：`[{action, args}...]` 在引擎内顺序执行、遇拒即停、返回逐步结果——成本远低于程序沙箱，收益是多步与按键组合的原子性。

### P4 · 子代理围栏 + 系统输入审批

> **状态：已接入（0.25.0，2026-12-07）。** `exec.agent.delegationDepth > 0` 时 L1 一律 `subagent_denied`
> （结果与审计带 `agentScope=subagent`）；一次性审批走 `ctx.get('approval')`，按 agent 闩锁：允许一次
> 即放宽该 agent，拒绝则**持续拒绝、不再问**；`cancelled` 不落闩锁（撤回不是决定）。没有审批缝且
> `requireSystemInputApproval`（默认开）为真 → `approval_unavailable`，不静默放行。

官方：子代理不能请求系统输入。wpm 目前 `takeover`/`keyInput` 只看设置，不看调用者是谁。建议在 `ctx.agents`/会话身份上取一次 agent 级别（`delegationDepth`），子代理一律降档到 quiet/uia；同时给 takeover 首次调用加一次性确认（或至少把 `policyIdleMs` 之外再加一个「本会话已确认」位）。审计里已记 `forced`，可直接复用。

### P5 · 拒码拆细 + 窗口变化检测

> **状态：已接入（0.25.0，2026-12-07）。** `stale_ref` 退役为 `stale_snapshot` / `stale_screenshot`；
> `window_changed` 比对快照记录的 rect 与标题指纹（**前台刻意不参与**：alt-tab 不移动任何控件）；
> 另补 `hover_unavailable` / `window_unavailable`。`window_unavailable` 只在「本 worker 确实为该 hwnd
> 发过快照」时才这么说，否则仍是 `no_hwnd` —— 不编造没观测到的历史。

- `stale_ref` 拆成 `stale_snapshot` / `stale_screenshot`（模型下一步不同：重拍 vs 重读树）；
- 快照与动作之间若目标窗口 rect/标题/前台集合变化，返回 `window_changed` 而不是继续按旧 rect 执行（官方 `WINDOW_CHANGED`）；
- 可选补 `hover_unavailable` / `window_unavailable`，与官方码表可对齐。

### P6 · 逐应用同意（可选，但这是官方安全默认）

> **状态：已接入但默认 off（0.25.0，2026-12-07）。** `appConsentMode: off\|allowlist`；allowlist 下写面
> 动作的目标 exe 必须在 `appConsentAllow`（精确、大小写折叠）**或**是当前前台窗口；**识别不到 exe
> 一律拒**（「查不了」不得读成「允许」）。默认保持 off 是刻意的：本插件不替用户改默认行为。

官方把「操作哪个应用」做成用户同意事件。wpm 在 level-4 通道下可以静默操作任何可见窗口。若不想引入交互弹窗，最低成本是**按进程可执行文件路径的允许清单**（默认空 = 只允许当前前台/用户点名的窗口），并把它写进审计。

### P7 · 提示段补一句坐标红线（低成本）

> **状态：已接入（0.25.0，2026-12-07）。** 提示段现在多两句：四档一句话 + 「`policy_denied` 意味着换更
> 安静的门，不是重试」。坐标红线仍在 SKILL.md §2/§6 里讲透（提示段是每轮都付的税，放不下细节）。

现提示段已含「点击报告≠验证」。SKILL §6 的第 1 坑（拿窗口 rect 当点击坐标）是最高频错误，值得在提示段加半句：「`snapshot` 的 rect 是客户区相对像素，点击必须用 `screenshot.screenRect` 或 `space:"image"`」。

---

## 四、不建议跟的

- **不要**为了对齐官方而把全量技能文本塞进系统提示：wpm 的 1 行 + 按需技能在 token 上明显更优，官方那套是被「非 preset Agent 只能走程序」的形态逼出来的。
- **不要**引入鼠标注入：官方 `toggleMouse`/`mouseMove` 走的是 provider 原生注入，而 wpm 的定位是「窗口消息/UIA 优先、鼠标注入全仓禁止」；takeover 的真光标已经覆盖了鼠标原语的必要场景。
- **不要**照抄 `USER_ACTIVE` 的 500ms/1000ms 复查参数：wpm 的 `policyIdleMs`（默认 3000）与其审计语义已经更保守。

---

## 五、复核入口

| 项 | 位置 |
|---|---|
| 工具契约（十一动作、参数、拒码） | `dsh-windows-parallel-mcp/src/schema/tools.json` |
| 模型技能 | `skills/wpm-desktop/SKILL.md`（三档代价 §4、拒码 §5、六坑 §6） |
| 坐标契约 | SKILL §2；引擎 `screenshot.screenRect` / `frameInset` |
| 读回验证 | `wpm_type` / `wpm_window` 的 tool description；`effect=readback-verified` |
| takeover 与注入边界 | `src/engine/takeover.ps1`、`src/engine/input-inject.ps1`（只允许 `INPUT_KEYBOARD`） |
| 官方对照源 | [computer-use-skill-changes.md](computer-use-skill-changes.md) §二/§五/§六 |

*最后更新：2026-12-07（wpm 0.24.0 对照官方 CUA 0.2.3-alpha.4）*
