# 官方 Computer Use（CUA）skill 变化：0.2.2-rc.5 → 0.2.3-alpha.4

> **范围**：`dsh-v0.2.2-rc.5`（0.2.2 线尾，现 `latest`/`next`）→ `dsh-v0.2.3-alpha.4`（2026-12-05，现 `alpha`）。
> **名词澄清**：DSH 没有给 CUA 发 `SKILL.md`。模型侧看到的「Computer Use skill」= `packages/experimental/cua/src/guidance.ts` 里的操作说明，注册为系统提示段 **`computer-use:dsh-cua`**，并按 provider 能力/held-input/system-input 三个变体注入；它描述的 `cua` / `cua_run_code` 工具面是同一份契约。本篇就把「这段文本 + 它描述的工具面 + 配套指南」当 skill 来记。
> **口径**：数字来自 §七 的 git 命令；模型可见的每一处措辞变化都给了 before/after；逐版其余变更见 `source-analysis/v0.2.3-alpha.{1..4}/README.md` 与 `dsh-023-notes.md`。

---

## 一、四车小计

| 车 | CUA 包改动（`packages/experimental/cua*` + `computer-use/**`） | guidance 行数 | 模型可见变化 |
|---|---|---|---|
| `rc.5`（基线） | — | 62 | — |
| `alpha.1` | **267 files / +21,692 / −2,341** | 93 | **技能文本重写 + 工具面换代**（一次大改） |
| `alpha.2` | 6 files / +6 / −6（全部 `package.json` 版本行） | 93 | **无** |
| `alpha.3` | 166 files / +6,133 / −1,833 | 96 | 应用身份/`launch`/`showDiff` + 3 篇指南 |
| `alpha.4` | **159 files / +7,291 / −856** | **117** | **四档打扰梯度 + 系统输入默认收紧 + `WINDOW_OBSCURED`** + 5 篇指南 |

> 结论先行：**a.1 是「措辞与形状」大改（窗口 ID 变字符串、截图变附件、PTC 桥变 `cua_run_code`），a.4 是「打扰模型与安全默认」大改（四档梯度、系统输入需要 opt-in、遮挡错误码细化）**；a.2 完全没动，a.3 是补丁级。

---

## 二、alpha.1：技能文本重写 + 工具面换代

### 2.1 工具面 before → after

| 面 | rc.5 | alpha.1 起（a.4 仍此形态） |
|---|---|---|
| 窗口 ID | `windowId: number` | **`windowId: string`**（provider 签发的不透明串，要求原样保留） |
| 观察输出 | 每个方法带 `options?: { emit?: boolean }`，`{ emit: true }` 是默认 | **`emit` 整套删除**；改为 `inspect(...values)` 显示选中的观察结果 |
| 截图 | `getScreenshot() -> { bytes: Uint8Array, mimeType, pixelWidth, pixelHeight, windowId }` | **`getScreenshot() -> Image`**（`attachmentId` / `path` / `width` / `height` 的已存储附件），必须交给 `inspect` 才可见 |
| 系统输入 | 能力字段 `systemPointer`；`mouseMove(..., { useSystemPointer: true })` | 能力字段 **`systemInput`**；所有输入方法统一 `{ useSystemInput: true }` |
| 鼠标原语 | 无 | **新增 `toggleMouse(mouseButton, direction)`**（原地点按/松开，不接受坐标） |
| 键盘原语 | 无 | **新增 `sendKeyEvent(key, direction)`**（单键 down/up，可发修饰键） |
| 动作参数自省 | 无 | **新增 `getActionSchema(action) -> JSON Schema`** |
| 应用发现 | `listApps`/`findApps`/`getState` 只列运行中应用 | 覆盖**已停止**应用：`isRunning: boolean` + 可选 `pid`；`findApps` 明确「发现不启动」 |
| 程序执行 | 「persistent PTC」+ 宿主提供的 bridge 初始化 | **`cua_run_code`**：跑 TypeScript 程序，`cua` 全局跨调用保留应用/窗口对象；`inspect(...)` 显示文本与图片 |
| 工具暴露面 | 单轨：满足 preset 才注册 `cua`，`agentPreset: false` 时全局注册 | **双轨**：命中配置 preset 的 Agent 拿 raw `cua`；**其余所有 Agent（含无 preset、无 preset registry）拿 `cua_run_code`**，只能经程序触达原生工具 |
| 引导注册 | 段名散落在 `index.ts` | 提取常量 `CUA_PROMPT_SECTION_NAME = 'computer-use:dsh-cua'`，并有 `withHeldInputGuidance()` / `withSystemInputGuidance()` 两个变体 |

### 2.2 文本里被改写的「硬句」

- 删除：`In persistent PTC, use the host-provided bridge initialization once ... cua comes from that bridge and is not a preinstalled global.` → 改为 `cua_run_code` 的「`cua` 全局已就绪」。
- 新增：`Call inspect(...values) to display selected observation results.`（整段的输出语义从「emit 到 sink」变成「inspect 到对话」）。
- 新增：`Window IDs are opaque provider-issued strings; preserve them verbatim.`
- 新增：`click, drag, and pressKey are convenience operations; sendKeyEvent, mouseMove, and toggleMouse are primitive operations.`
- 保留并强调：`Actions report dispatch evidence, not verified completion.`（这条从 rc.5 就在，a.1 后成为全部动作的解读基线）。
- 55 篇指南整批进线里，与本 skill 直接相关的 7 篇（挂 `v0.2.2-rc.*` 目录、落地在 a.1）：`cua-system-input`、`cua-held-inputs`、`cua-activity-helper`、`cua-native-platform`、`cua-macos-provider`、`cua-partial-observations`、`cua-agents-without-preset`。

---

## 三、alpha.2：零变化

6 个文件全是 `package.json` 版本行；`guidance.ts` **逐字节未变**（93 行）。CUA 侧无需任何动作。

---

## 四、alpha.3：+3 行文本、3 篇指南（补丁级）

### 4.1 文本新增

- **`CuaAppInfo`**：`{ id, displayName, identity: string | null, isRunning, pid? }`；**同 id 的条目要用 `identity` 或 `String(pid)` 消歧**，`id` 原样回传 `cua.getApp`。
- **`findApps(query: string | null)`**：空串/null = 列出全部可发现应用，**不设匹配数上限**；非空查询过量匹配**直接拒绝而非截断**；纯空白字符串拒绝、不 trim。
- **`app.launch()`**：请求启动一个新的应用实例。
- `getAccessibilityTree(options?: { …, showDiff?: boolean })`：新增 `showDiff`。
- `getWindow` 措辞改为「按平台规则校验窗口」。

### 4.2 三篇指南（挂 `docs/upgrade-guide/v0.2.3-alpha.2/` 目录，落地在 a.3）

| 指南 | 变化 |
|---|---|
| `cua-macos-show` | macOS `show()` 语义补全（不激活、只还原） |
| `cua-windows-partial-observations` | Windows 部分观察能力 |
| `windows-cua-identities` | Windows 应用身份模型（对应上面的 `CuaAppInfo.identity`） |

---

## 五、alpha.4：四档打扰梯度 + 系统输入默认收紧 + 5 篇指南

### 5.1 文本新增（62 → 93 → 96 → **117** 行，本轮 +21）

**① 四档打扰梯度（全新段落，默认注入）**

```
1. Level 1 — System input.       系统鼠标/键盘，会打断用户自己的输入
2. Level 2 — Foreground focus.   激活目标应用，抢走焦点；不需审批
3. Level 3 — Background window restore. 后台还原最小化窗口，不改焦点
4. Level 4 — No interruption.    全程后台，不还原、不抢焦点、不用系统键鼠
```

配套指令：`Use the least disruptive action that can complete the task. Start in the background.`；有默认动作可用时**优先 `invoke(id)` 而不是 click/坐标点击**（`invoke` 通常不需激活、从不移动指针）；只有操作必须前台时用 `app.activate()`，且要先解释焦点变化。`systemInput` 能力为真时该段替换成允许请求的版本 + 审批说明。

**② 系统输入审批段（`systemInputApproval`）**：`Pass useSystemInput: true only when less disruptive actions cannot complete the task.`；审批开启时**第一次**系统输入会询问用户；审批/拒绝持续到会话关闭或 DSH 重启；**每次系统操作都要重新传 true**；**子代理不能请求系统输入**。

**③ 平台输入注记占位符 `PLATFORM_INPUT_NOTES = '{platform-input-notes}'`**：provider 用自己的平台说明替换（或置空），把「平台差异」从共享文本里拆出去。

**④ `WINDOW_OBSCURED` 语义**：`FOREGROUND_REQUIRED` 不再是「先激活再重试」的万能解——遮挡点返回 `WINDOW_OBSCURED`，**不能原样重试**，要按错误里点名的替代做法处理。同时 `mouseMove` 的 `hoverRoute` 增加 `'window-message'` 取值。

### 5.2 五篇指南（挂 `docs/upgrade-guide/v0.2.3-alpha.3/` 目录，落地在 a.4）

| # | 指南 | 变更要点 |
|---|---|---|
| 1 | `cua-application-authorization` | macOS/Windows helper 原生 `getApp` 授权记录**省略 `authorization.persistable`**；握手仍协议 1。旧 helper 显式回 `false` 时，即使 profile 里已有长期授权，Host 只按**本次会话**的授权决定。迁移：配了 `helperPath` 时**先升 Host 再换 helper**（旧 Host 要求该字段），Windows 要装完整产物；自定义客户端必须接受省略 `persistable` 的授权记录 |
| 2 | `cua-macos-other-spaces` | 其他桌面（Space）窗口改为**原位显示**：`show()` 保持键盘焦点与焦点所在桌面不变，其他桌面已显示的窗口回 `dispatched: false`；无法确认还原/焦点归还回 **`BACKGROUND_RESTORE_UNAVAILABLE`**；已关闭窗口 `WINDOW_UNAVAILABLE`；应用已在前台时 `activate()` 回 **`dispatched: false`**（有限等待前台与桌面切换稳定）；辅助功能未暴露的其他桌面窗口读树回 **`WINDOW_ON_OTHER_SPACE`**（不再是空树）；坐标越出该应用全部窗口回 **`HOVER_UNAVAILABLE`**（不再 `NATIVE_ERROR`）；其他桌面窗口的 `FOREGROUND_REQUIRED` 不再建议 `app.activate()`，改建议换当前桌面窗口/请用户切桌面。台前调度下的侧栏窗口有单独的「短暂聚焦—切桌面—再回复焦点」路径，用户可见 |
| 3 | `cua-macos-window-obscured` | macOS 把「目标点被遮挡」从 `FOREGROUND_REQUIRED` 拆成 **`WINDOW_OBSCURED`**：应用在前台、点在所选窗口内、但该点被其他窗口（Dock / 上层窗口 / 其他应用 / 同应用另一窗口）接收；消息给出遮挡者类型、**千分比遮挡区域**和替代做法。Windows 本来就这样。按错误码分支的程序（含 `cua_run_code` 里捕获的 `NativeError`）要处理；**禁止 `activate()` 后原样重试** |
| 4 | `cua-system-input-default` | **省略 `blockSystemInput` 的 profile 现在默认禁止系统输入**：模型**看不到 `useSystemInput` 参数**，程序硬传会在询问用户前报错；`requireSystemInputApproval: false` 也受此限制。迁移：插件详情页开「允许请求使用系统鼠标和键盘」，或对已有 `ui-cua` 条目设 `blockSystemInput: false`（原生提供方显式设置的值优先，开关管理时把该字段移到 `ui-cua`）；用 `getCapabilities().systemInput === true` 校验；直接调 `CuaBackend.getGuidance(kind, systemInput)` 时第二个参数必须是当前生效能力 |
| 5 | `macos-cua-foreground-input` | 用户正在操作 Mac 时，需要前台的动作可能被拒：默认检查**最近 500ms 整机输入**，忙则在 500ms/1000ms 复查；`activate` 每 1s 复查最多 4s，`show` 每 500ms 复查最多 2s。新错误码 **`USER_ACTIVE`**（最后一次检查仍有近期输入）、**`DESKTOP_QUEUE_TIMEOUT`**（排不到桌面执行队列队首）、**`INPUT_GAP_TIMEOUT`**（检查延迟，无法确认截止时已空闲）。三者都表示**本动作未派发**；可按 `inputGap.{show,activate,useSystemInput}` 单独配 `quietForMs` / `maxWaitMs` / `events`（`keyboard` 或 `all`）；指定 `helperPath` 时 helper 要一起升级 |

### 5.3 模型可见的「当前技能全文」骨架（a.4）

1. 开场：能力自省、`inspect`、`SESSION_LOCKED`、`getApp` 需用户同意、拒绝后不得绕过
2. **四档打扰梯度**（本车新增，按 `systemInput` 能力二选一）
3. 类型与签名区（`ActionResult` / `JsonValue` / `CuaAppInfo` / `App` / `Window`）
4. 发现：`getCapabilities` / `listApps` / `findApps` / `getState` / `getApp`
5. 窗口：`getWindows` / `getWindow` / `launch` / `activate` / `show`
6. 无障碍：`getAccessibilityTree` / `listActions` / `getActionSchema` / `invoke` / `performAction` / `setValue` / `selectText`
7. 截图：`getScreenshot`
8. 鼠标：`mouseMove` / `toggleMouse` / `click` / `scroll` / `drag` + 坐标规则与错误码纪律
9. 键盘：`typeText` / `paste` / `pressKey` / `sendKeyEvent`
10. **平台输入注记**（占位符，provider 填入）
11. 变体追加：held-input（按下跨程序/跨轮保持，成功后系统提醒列出未释放按键）与 system-input 审批段

---

## 六、集成方/插件作者要跟着改什么

| 面 | 动作 |
|---|---|
| 按错误码分支 | 补 `WINDOW_OBSCURED`、`WINDOW_ON_OTHER_SPACE`、`BACKGROUND_RESTORE_UNAVAILABLE`、`HOVER_UNAVAILABLE`、`USER_ACTIVE`、`DESKTOP_QUEUE_TIMEOUT`、`INPUT_GAP_TIMEOUT` |
| 截图结果 | `bytes`/`pixelWidth` → 已存储 `Image` 附件（`attachmentId` / `path` / `width` / `height`），显示走 `inspect` |
| 窗口标识 | `number` → **不透明 `string`**（持久化、比较、日志别做数值假设） |
| 程序模式 | 旧的 persistent PTC bridge → `cua_run_code`（`cua` 是程序内全局） |
| 工具暴露 | 非 preset Agent 只拿 `cua_run_code`；要 raw `cua` 就配 preset |
| profile | 系统输入默认关；要开就 `ui-cua.blockSystemInput: false` 并核 `getCapabilities().systemInput` |
| helper | 先升 Host 再换 helper；Windows 装完整产物；`inputGap` 配置与 helper 同步 |
| 授权记录 | 接受省略 `authorization.persistable`；旧 helper 显式 `false` 时按会话授权处理 |

---

## 七、复核命令

```bash
repo=E:/test/rewrite-agently/deepseek-harness
# 四车 CUA 改动规模
for r in "dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.1" "dsh-v0.2.3-alpha.1 dsh-v0.2.3-alpha.2" \
         "dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3" "dsh-v0.2.3-alpha.3 dsh-v0.2.3-alpha.4"; do
  set -- $r; echo "== $1 -> $2"
  git -C $repo diff --shortstat $1 $2 -- 'packages/experimental/cua*' 'packages/computer-use/**'
done
# 技能文本行数
for t in dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.{1,2,3,4}; do
  echo -n "$t: "; git -C $repo show $t:packages/experimental/cua/src/guidance.ts | wc -l
done
# 文本逐车 diff（技能本体）
git -C $repo diff dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.4 -- packages/experimental/cua/src/guidance.ts
# 本车 5 篇指南
git -C $repo diff --name-only --diff-filter=A dsh-v0.2.3-alpha.3 dsh-v0.2.3-alpha.4 \
  -- 'docs/upgrade-guide/**/guide.md' | grep -iE 'cua|computer'
for d in cua-application-authorization cua-macos-other-spaces cua-macos-window-obscured \
         cua-system-input-default macos-cua-foreground-input; do
  git -C $repo show dsh-v0.2.3-alpha.4:docs/upgrade-guide/v0.2.3-alpha.3/$d/guide.zh.md | head -20
done
```

## wpm 对标结果（2026-12-07）

同源的 Windows 侧插件 `dsh-windows-parallel-mcp` 已按本文件的四档语义发布 0.25.0：遮挡（`window_obscured`，只在 L1/L2）、原语按级准入（`scroll`/`hover`/`key`/`drag`/`mouse`）、批处理（`sequence`，非程序面）、子代理围栏与一次性系统输入审批、`stale_ref` 拆码 + `window_changed`、逐应用同意（默认 off）、提示段补四档。差距的逐条状态见 `wpm-cua-alignment-case.md` 的 P1–P7 各节。

*最后更新：2026-12-07（0.2.3 线四车；「skill」= `guidance.ts` 系统提示段 `computer-use:dsh-cua` + `cua`/`cua_run_code` 工具面）*
