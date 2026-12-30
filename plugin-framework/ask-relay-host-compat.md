# IM 桥接的审批 / 提问远程对接：七家实现的注册姿态与缺通道兜底

> 取证日期：2026-12-03（Asia/Shanghai）。宿主侧事实对 `@deepseek-ai/cordis@4.1.0`（DSH 0.2.2-rc.5 线）复核。
> 全部结论来自**读源码**（npm tarball + 各仓 GitHub），未在对方环境实跑；行号为调研时快照，升级后需重新定位。
> 起因：`dsh-im-union#3`「启用后工具审批与交互提问全部静默失效，报 `no approval channel is available`」。

---

## 0. 结论前置

**「探测式订阅 + 空答案兜底」是两颗独立的雷，不是同一种病。**
探测只在「把非函数塞进 listener 位」时才致命；空答案兜底是纯语义问题，跟探测无关。
七家里只有 dsh-im-union 0.5.10/0.5.11 两颗同时踩满。

| 症状 | 真正致命的写法 | 谁踩过 |
|---|---|---|
| 两条 waterfall 在第一个节点就断，报 `no approval channel is available` | `ctx.on(event, {}, handler, options)` —— 空对象当 listener | im-union 0.5.7 / 0.5.10 / 0.5.11 |
| 模型收到「用户答了空」而不是「没人能答」 | `next` 缺位时返回 `{ answers: [] }` | im-union 0.5.11 |

---

## 1. 为什么探测从根上不成立（cordis 侧的决定性证据）

`@deepseek-ai/cordis@4.1.0` `lib/index.js`：

```js
on(name, listener, options) {
    if (typeof options !== "object") options = { prepend: options };
    this.ctx.fiber.assertActive();
    listener = this.ctx.reflect.bind(listener);   // ← 不校验 callable
    const result = this.bail(this.ctx, "internal/listener", name, listener, options);
    if (result) return result;
    return this.register(label, name, listener, options);
}
```

`reflect.bind` 是 `new Proxy(callback, { apply })` —— 对 `{}` 也构造成功。于是：

1. `ctx.on(event, {}, handler, options)` **不抛错**，入表并返回退订器；
2. 探测逻辑 `if (typeof ret === 'function') return ret` 立刻返回，**后续正确形态永不尝试**；
3. 真正炸在派发：`waterfall` 走 `Reflect.apply(callback, thisArg, [...args, next])`，
   `{}` 不是函数 → `TypeError: Function.prototype.apply was called on #<Object>`；
4. 又因为 `options` 被写成 `{ prepend: true }`，坏监听器 **unshift 到链首**，整条链在第一个节点就断。

真机实测（真 cordis 4.1.0）：

```
approval/request        => THROW: Function.prototype.apply was called on #<Object>, ...
user-questions/request  => THROW: 同上
网页 UI 监听器命中次数   = 0
warns                  = []        ← 一条都没有，try/catch 全程未触发
```

**没有 warn** 是这条 bug 最贵的地方：`ctx.on` 没抛错 → 探测第一档被判「成功」→
`subscribeEvent` 的 try/catch 一次都没进 → 界面无提示，只有工具侧报
`no approval channel is available`，极易被误判成宿主 bug。

### 签名从未变过，探测没有兼容价值

逐版实测 `ctx.on.length`：`4.0.1-rc.1` / `4.0.2` / `4.0.4` / `4.0.5` / `4.0.6-alpha.2` /
`4.1.0` / `4.2.0-alpha.2` —— **全部为 3**（`on(name, listener, options)`）。
「4 参 + options」这个代际在 cordis 上从未存在，`attempts` 的第三档是凭空造的历史包袱。

---

## 2. 七家横向对照

| 项目 | 注册姿态 | 兼容策略 | 缺通道时的审批 | 缺通道时的提问 | 抢不抢 waterfall |
|---|---|---|---|---|---|
| **dsh-im-union 0.5.11** | 三档 `attempts` 探测，首档 `ctx.on(e, {}, handler, opts)` | 靠「抛不抛错」猜签名 | `next` 缺位 → `'unavailable'`（合法） | `next` 缺位 → `{answers:[]}`（**伪造**）；`EMPTY_ANSWER_FOR` 还用于 abort/timeout | `{global,prepend}` 抢在网页 UI 前 |
| **dsh-im-union 0.5.8 / 0.5.9** | 单一 3 参，listener 恒为函数 | 不探测 | `'unavailable'` | 观察者只 warn，不合成 | 同上 |
| **dsh-mobile-plugin 0.5.156** | 单一 3 参 `ctx.on('approval/request', (req,next)=>…, {prepend:true,global:true})` | **按宿主代际分支装不装桥**：0.1.x 有 apiProxy 就不装，0.2.x 才装 | `holdForPhone`：手机没答就挂着等人回来；`NO_PROVIDER` **不算结论**，继续等 | 同左；`settle(entry,null)` 表示手机没结论，**不合成 answers** | 抢（prepend），但**故意**：桌面转发器会一直等桌面回答、不调 next |
| **dsh-telegram-channel 0.3.5** | 单一 3 参，**无 options**（不 prepend） | 不探测 | `Promise.race([tgPromise, gui])`；`gui` reject 就清 TG 侧 | `isNoQuestionAnswererError` 命中 `NO_PROVIDER` → 返回**永不 settle 的 Promise**，等 TG | 不抢，纯旁路镜像 |
| **ds-harness-remote**（liguobao） | 完全不订阅这两个事件 | 走宿主 gateway | 走 `$events/result` RPC（`{clientId,eventId,outcome}`） | `HarnessQuestions` 只接 `wait.timed===true` 的限时提问，其余不管 | 不抢（在 gateway 层） |
| **dsh-Go**（ccch1mneyyy） | 单一 2 参，函数字面量；`attempts` 命中 0 | 直接改宿主（`runtime/patches/*.diff`） | `forwardWaterfall(..., ()=>Promise.resolve('unavailable'))` | `throw denied()`，**绝不**构造 `{answers:[]}`；返回逐字段校验 | 不在 waterfall 上抢，`pendingRemoteEvents` + `dshGoTaskReady` 确定性排序 |
| **@xmanrui/dsh-im 5.11.0** | 单一 3 参 + `{global:true, prepend:true}`，listener 为箭头函数（`plugin-src/host/modern-harness-api.mjs:296-305`） | 不探测；改为**按宿主 API 代际分支**（`modernHarnessApi` 只在 0.2.x 装） | **双 provider 竞速**：IM pending 与 `next()` 同时起跑，先到者 `settle`，输家 `withdraw` 并广播 `outcome:'unavailable'`；`settle('unavailable')` 只在**两边都不可用**时才发生 | **同一个竞速模型**：`Promise.race([native, im.promise])`；`native` 拒绝且 `code==='NO_PROVIDER'/'ASK_ABORTED'` → **返回 `new Promise(()=>{})` 永不 settle，继续等 IM**；其它错误才 warn | 抢（prepend），但用**竞速**而非独占 |
| **@michengai/dsh-im-connect 1.0.58** | 单一 3 参 + `{global:true, prepend:true}`，listener 为箭头函数（`src/engine/gateway.ts:295-305`） | 不探测；对 0.1.1 的**可变 provider** 另走 `internal/service` 装饰分支（`installLegacyUserQuestionService`，退避重试 8 次） | `ApprovalBroker.wait(sessionId, APPROVAL_WAIT_MS=5min, signal)`；投递失败 → `broker.cancel` + 回 `refused`；超时 → `announceApprovalTimedOut` 后回 `cancelled`（**不伪造 reject**） | `QuestionBroker.begin(...)` 返回的 Promise 只由 `answer()` resolve、由 `cancel(reason)` **reject**；`answers:[]` 只作累加器初值，**从不作兜底返回** | 抢（prepend），但**先查绑定**：`bindingForSession` 为空就 `return next()` 让给宿主 |

### 三条路线

**路线 A · 宿主内部（dsh-Go / ds-harness-remote）** —— 改宿主源码，或走 gateway 私有 RPC
（`pendingRemoteEvents` + `$events/result`）。不需跨代兼容，「探测签名」这个需求从根上不存在。
最干净，但第三方插件做不到。

**路线 B · 插件旁路（telegram-channel / mobile-plugin / xmanrui dsh-im / dsh-im-connect）** ——
共同硬纪律：

- listener 永远是函数字面量，从不探测；
- `NO_PROVIDER` 被显式识别为「**不是结论**」，要么继续等、要么返回永不 settle 的 Promise；
- IM 没答就是**没结论**（`settle(entry, null)` / `cancel(reason)`），不是「用户选了空」。

**路线 C · im-union 0.5.11** —— 探测 + prepend + 空答案兜底三样全占。探测是历史包袱，
prepend 合理（桌面转发器确实不调 next），**空答案兜底是真正多余的那一样**。

---

## 3. 两条最值得抄的范式

### 3.1 「双 provider 竞速」替代「独占 claim」（xmanrui dsh-im）

`modern-harness-api.mjs:557` 起的注释把动机写得很清楚：**独占 claim 会把问题从 Web 上整个拿走**，
留给正在看那个 Session 的人一张答不了的卡。所以它改成：

```js
const native = Promise.resolve().then(() => next()).catch((error) => {
  nativeError = error
  if (!imAvailable) throw error
  // NO_PROVIDER 是预期状态（纯 IM 会话没有 client 连着），不是失败
  if (error?.code !== 'NO_PROVIDER' && error?.code !== 'ASK_ABORTED') {
    console.warn('[dsh-im] the host user-question answerer failed; waiting for the IM answer:', error)
  }
  return new Promise(() => {})       // ← 永不 settle，把裁决权留给 IM
})
const result = Promise.race([native, im.promise])
```

配套还有一条容易忽略的坑（同文件 576-590 行注释）：**不要把外层 turn 的 signal 借给问题**。
`dsh-agent-loop` 一个 turn 一个 abort controller，所有工具调用共用；`run_code` 与
worker code runtime 都是**监听 abort 事件**而不是读 `signal.aborted` —— 用 turn signal 退休
一张 Web 卡片，会连带杀掉那个只是在等答案的程序（`code run failed (abort)`）。
正解：给问题一个私有 `AbortController`，把上游 abort **转发**进来。

### 3.2 「按宿主代际分支装桥」替代「猜函数签名」

把「兼容」从「猜函数签名」上移到「判断宿主版本 / 判断 API 在不在」：

- mobile-plugin：0.1.x 有 `apiProxy` 就不装桥，0.2.x 才装；
- xmanrui dsh-im：`modernHarnessApi` 只在 0.2.x 装，0.1.x 走另一条；
- dsh-im-connect：新版走 `ctx.on`，0.1.1 的**可变 provider** 走 `internal/service` 装饰
  （`installLegacyUserQuestionService` + 退避重试），两条路互不干扰。

这是可直接抄的更稳范式 —— 但注意 YAGNI：若你的插件 peer 已覆盖整条目标线，
本轮不必引入（如 im-union 当前 peer 已覆盖 4.0.2–4.1.x）。

---

## 4. 对「探测 + 空答案 = 必坏」的修正

这个猜测方向对，但要分三层：

1. **探测本身不致命，探测 + 非函数 listener 才致命。** 若首档写 `ctx.on(e, handler, options)`
   （3 参、listener 是函数），顺序再乱也只是白跑几次 try。
2. **空答案兜底与探测完全独立。** `{answers:[]}` 让观察者变 claim 者，模型收到「用户答了空」
   而不是「没人能答」。telegram / mobile / xmanrui / connect 四家都为此专门写了
   `NO_PROVIDER` 分支 —— 是被反复踩过的坑。
3. **各家不探测的原因不同**：dsh-Go 能改宿主所以不需要；mobile-plugin / xmanrui / connect
   是**按宿主代际分支**，不是猜签名。

---

## 5. 可抄 / 不可抄

| 做法 | 来源 | 能否抄 |
|---|---|---|
| listener 恒为函数、删掉探测 | 全部六家 | ✅ 必抄 |
| 缺通道回合法语义值（`unavailable` / 继续等），不合成空载荷 | dsh-Go / mobile / TG / connect | ✅ 必抄 |
| `NO_PROVIDER` 显式识别为「不是结论」 | mobile / TG / xmanrui | ⚠️ **只对 claim 者成立**：持有裁决权的一家继续等 / 返回永不 settle 的 Promise；**observer 形态（如 im-union）只能在日志上分流、照样 rethrow** —— 在 observer 上挂住会把「一次明确的失败」变成「工具永远不返回」 |
| 双 provider 竞速（IM 与 `next()` 同时起跑，先到者赢） | xmanrui dsh-im | ⚠️ 方向对，改动面大，另开版本做 |
| 给问题私有 AbortController，转发上游 abort | xmanrui dsh-im | ⚠️ 同上，属提问面增强 |
| 按宿主代际分支装桥，而不是猜签名 | mobile / xmanrui / connect | ⚠️ 长期方向；peer 已覆盖时 YAGNI 暂不做 |
| 逐字段校验回来的答案 | dsh-Go | ✅ 已有 `normalizeAnswers` 类逻辑的保持 |
| 改宿主 / 用 `$events/result` 私有 RPC | dsh-Go / remote | ❌ 插件无宿主写权限，跨版本无保证 |
| `prepend` 抢在网页 UI 前 | im-union / mobile / xmanrui / connect | ✅ 保留，但理由要写对（桌面转发器不调 next） |

---

## 6. 教训（写给下一个写 IM 桥的人）

1. **永远不要用「抛不抛错」判断 API 签名。** 注册期不校验 callable 的框架上，
   语义错误会伪装成调用成功，失败延迟到派发期，而且没有日志。
2. **`ctx.on` 的第二个参数只允许函数。** 想兼容多代，判版本 / 判能力，不要判 arity。
3. **「没人能答」和「用户答了空」是两件事。** 前者要么继续等，要么抛错；绝不能合成载荷。
4. **抢 waterfall 之前先查自己有没有资格。** connect 的 `bindingForSession` 为空就
   `return next()`，比无条件 prepend 安全一个量级。
5. **回归用例必须用真 cordis 跑一次派发。** im-union 0.5.10/0.5.11 的 781+ 例全绿却漏掉本
   bug，根因就是没有一处真的 `waterfall()` 过一次。
6. **发版前核对产物哈希。** 0.5.10 的 `interaction.js` 与 0.5.7 毒版逐字节相同，
   `src/` 与 `lib/` 双双回退，说明发版用的是一份早于 0.5.8 的工作区快照。只 grep 标志串不够，
   要把**函数体本身**和源码产物 diff 一遍。
7. **先认自己的形态，再决定抄谁的兜底。** claim 者与 observer 对「没有答案方」的正确反应相反：
   claim 者该等（它持有裁决权），observer 该放手（裁决权在宿主）。照抄别的形态的兜底，
   等于把别人的正确解装成自己的新 bug。

---

## 7. 出处

- 宿主：`@deepseek-ai/cordis@4.1.0` `lib/index.js`（`on` / `register` / `reflect.bind` / `waterfall`）。
- 本仓：`dsh-im-union@0.5.7 / 0.5.8 / 0.5.9 / 0.5.10 / 0.5.11` npm tarball 逐版解包对照。
- `dsh-mobile-plugin@0.5.156`、`dsh-telegram-channel@0.3.5`、`ds-harness-remote`、`dsh-Go`：
  调研快照见对应仓 `lib/` 与 `src/`。
- `@xmanrui/dsh-im@5.11.0`：`plugin-src/host/modern-harness-api.mjs`。
- `@michengai/dsh-im-connect@1.0.58`：`src/engine/gateway.ts`、`src/engine/approval.ts`、
  `src/engine/question.ts`。
