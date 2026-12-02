# 会话与子代理感知的工具入口门控

> **读者**：自有插件暴露了大工具面（≥10 个工具 / 每个 schema 数百 token），发现冷启动 token 高、或一个会话解锁后别的会话和子代理全被连带拉起。
> **结论先行**：把「工具是否进入声明」做成 `(agent, session) → boolean` 的纯函数，用 `ctx.tools.register(tool, { when })` 承接；**不要**用「活动时注册 / 闲置时反注册」的封印法。
> **取证基线**：`deepseek-harness@0.2.3-alpha.2`（`4b399c39a6d1`）。锚点写作 `<ws>/deepseek-harness/…`，行号会随版本漂移，锚点是「命中文本」而不是「命中行号」。

---

## 一、问题：token 税的三重污染

一个 34 工具的大面（`bcdp_*`）加一个 MCP 桥（`mcp_bridge_*` + `tool_discover`）在真实会话里制造三种开销，三者常被混为一谈：

| 层 | 表现 | 典型量级 |
|---|---|---|
| **L1 静态税** | 每个会话、每个子代理的 system prompt 里都躺着全套 schema，哪怕这一轮只用一次 | 一万 token 起 |
| **L2 跨会话泄漏** | 会话 A 里 `help` 解锁过，会话 B 新开也全亮 —— 因为活动状态是**进程级** `boolean` | 全额重复 L1 |
| **L3 跨代理泄漏** | 子代理（`delegationDepth > 0`）继承同一份注册面，但它的任务往往只需要 3 个核心工具 | 每个子代理再一份 |

关键判断：**L1 是设计问题，L2/L3 是状态建模问题**。省 token 靠 `when`；不串味靠把状态从「进程级」改成「按 sessionId 索引」。两件事可以一起做，但根因不同，分开验。

---

## 二、宿主机制事实（六条）

### 2.1 `when` 是入口门控，false 时零 token

`ToolRegistrationOptions.when` 的契约原文：「False excludes it from both declarations and dispatch」。判定 false 的工具**不进 schema、也不可派发**——不是执行期拒绝，是声明期消失。这才是「省 token」的正确位置。

```ts
// <ws>/deepseek-harness/packages/core/tools/src/contracts.ts
/** Lifecycle-owned conditions for a registered tool. */
export interface ToolRegistrationOptions {
  /**
   * Decide whether the step's requests may call the tool. Omission enables
   * it. False excludes it from both declarations and dispatch; rejection fails
   * step preparation. ...
   */
  readonly when?: (context: ToolActivationContext) => boolean | Promise<boolean>
}
```

### 2.2 谓词抛错会炸整轮 —— 必须 fail-open

同一条注释的后半句：「rejection fails step preparation」。`resolve()` 会在**每步、每个可见工具**上跑一遍谓词，任何一次抛错都会包成 `ToolActivationError`，让**整个 step 准备失败**。这是本方案唯一的「炸整轮」风险点。

**铁律**：判定函数整体 `try/catch`，异常一律 `return true`（可见）。绝不 fail-closed——用户宁可多花 token，也不能接受整轮直接失败。

### 2.3 `restrict` 是 per-agent-scope 掩码，且从插件 fiber 调必抛

```ts
// <ws>/deepseek-harness/packages/core/tools/src/index.ts  restrict(filter)
const scope = scopeOf(this.ctx)
if (scope === undefined) {
  throw new Error('tools.restrict() requires a scoped context (agent.ctx): '
    + 'a context-global restriction would mask every agent — deny the tool for the intended agent instead')
}
...
const known = this.view(scope).restrictableNames
const unknown = [...allow ?? [], ...deny ?? []].filter(name => !known.has(name))
if (unknown.length > 0) {
  throw new Error(`tools.restrict() names unknown global tool...`)
}
```

两个必记结论：

1. 只有 `agent.ctx`（scoped）能调；插件 `apply()` 里的 `ctx` 调必抛。
2. 名单必须在**当前可见**的全局名里。**这一条直接判死刑了「反注册封印」方案**：如果工具闲置时被反注册，那么冷会话里任何静态 `deny: ['bcdp_click', …]` 或 preset 的 `allow: […]` 都会抛错。

### 2.4 子代理身份要读持久 header，不能用创建事件的 source

```ts
// <ws>/deepseek-harness/packages/subagent/subagent/src/depth.ts
export function delegationDepthOf(agent: Agent): number {
  const runtime = agent.options.subagentDepth
  ...
  // The header value was validated at the session boundary
  return Math.max(agent.session.header.delegationDepth ?? 0, runtime ?? 0)
}
```

`header` 是权威且**单调**：续跑的子代理带着新 options 回来，按 0 起算会让它以为自己还是顶层。而 `agent/created` 的 `source`：

```ts
// <ws>/deepseek-harness/packages/core/agent/src/runtime-types.ts
export type SessionStartSource = 'startup' | 'resume' | 'clear' | 'compact'
```

**没有 `delegation`**。用事件 source 判子代理是错的方向，用 `delegationDepthOf(agent)` 才对，且重启/续跑仍成立。

### 2.5 子代理 scope 不是父 scope 的后代

`createScope(loopCtx, this)` 让每个 agent 独立成 scope。这意味着：

- 父会话的 scoped 注册**不会**顺流给子代理 —— 隔离是好事；
- 但反过来，「靠 scoped 注册给每个 agent 装工具」的方案，必须给**每个**子代理再装一遍，34 个工具 × N 个 agent 的注册与 disposer 记账，成本远高于一个同步谓词。

### 2.6 preset 是唯一现成的声明式子代理白名单

`tool-subagent` 的配置面只有 `provider / toolName / modelSelection / agentPreset / allowedAgentPresets / maxDepth`，**没有** child `toolFilter`。唯一的下传通道是：

```ts
// <ws>/deepseek-harness/packages/subagent/subagent/src/child-agent.ts
if (composition.toolFilter !== undefined) childCtx.tools.restrict(composition.toolFilter)
```

即：调用方显式传 `toolFilter` 才会 restrict。所以「某个子代理需要浏览器」的表达方式是 **`agentPreset` + preset 侧 `toolFilter`**，或者在你插件的 `subagentAllow` 配置里放行。不要为此去改上游字段。

---

## 三、唯一规则表

所有实现都只抄这一份，抄错就漂移：

```
core 工具（help / discover / activate 等入口）        → true
无 agent（全局视图、doctor、非会话装配）              → true      # fail-open
depth(agent) > 0                                    → subagentAllow 命中 toolName 或 surface ? true : false
depth(agent) = 0                                    → eager(surface) || grants.get(sessionId)?.has(surface)
任何异常                                              → true      # fail-open
```

配套三个数据：

| 结构 | 类型 | 语义 |
|---|---|---|
| `grants` | `Map<sessionId, Set<surface>>` | 会话内已解锁的「面」。**内存态、不持久化** |
| `eager(surface)` | 配置函数 | 进程级：哪些面默认就开（逃生阀 `entryGateOff` 关掉整条门控） |
| `subagentAllow` | `string[]` | 子代理白名单（surface 名或工具名），默认空 = 只留 core |

`grants` 不持久化是**有意的**，与宿主的 MCP on-demand 装载同语义（「in-memory only, never persisted」）：解锁属于「本进程本次会话的能力记忆」。代价是 resume 后 grant 为空，表现为「续跑会话工具突然没了」——所以必须留一个**常驻入口**（`help` / `discover`）让模型能自救，并在 doctor 里写清。

---

## 四、实现：两条路径，选一个当主判定

### 4.1 主判定 —— `when`（推荐）

```ts
// 注册只做一次，判定下沉到谓词
ctx.tools.register(tool, {
  when: ({ agent }) => {
    try {
      return gate.allowed(agent, tool.name, 'browser')
    } catch {
      return true            // 绝不 fail-closed
    }
  },
})
```

好处：

- 注册面恒定 → `restrictableNames` 恒稳 → 静态 `deny`、preset `allow`、doctor 都说得准；
- 无 disposer 记账，无「注册/反注册」的时序竞态；
- 一次注册，N 个 agent/会话零额外成本。

谓词里能读到什么：`{ agent, modelSelection, signal }`。`agent.session.id` 与 `agent.session.header.delegationDepth` 都在。

**易错**：prompt 装配上下文（`AssembleContext`）只有 `session` / `scope` / `signal`，**没有 agent**。判深度要显式读 `context.session.header.delegationDepth`，不要依赖「scope key 恰好是 agent」这个恰好成立的巧合。

### 4.2 兜底 —— `restrict`（只处理没接门控的第三方工具）

```ts
ctx.on('agent/created', async ({ agent }) => {
  if (delegationDepthOf(agent) === 0) return
  const visible = new Set(ctx.tools.schemas(agent).map(s => s.name))
  const deny = HARD_DENY.filter(n => visible.has(n))   // 求交，规避 unknown 抛错
  if (deny.length === 0) return
  agent.ctx.tools.restrict({ deny })                    // 必须 agent.ctx
})
```

三条纪律：

1. 名单与「当前可见名」求交；未知名的正确做法是降级成 warn 日志，不是让整轮挂掉。
2. 只在 `depth > 0` 时收紧；对顶层会话 restrict 会把用户自己的工具也遮掉。
3. 监听要串行——子代理可能在注册完成前就开始第一步。

### 4.3 ⛔ 两种手段并存 = 双重真相

反注册封印会让 `restrictableNames` 缩水（静态 deny 抛错），而 `when` 判定又让 `surface()` 的自检撒谎。**改造必须一次性替换，不做并存开关。**

---

## 五、事故解剖：两个真实病灶

### 5.1 `browser-cdp`：进程级活动状态 + 从插件 fiber 调 restrict

- `browserActive` / `browseBatchDepth` 是模块级变量 → **L2 跨会话泄漏**的唯一来源；`maxSessionDepth()` 这类「跨会话取最大」的写法是同一个 bug 的变体。
- 「活动时注册 34 个工具、闲置时反注册」的封印法 → 注册面变动态，静态 deny/preset allow 在冷会话必抛。
- `tryRestrictSession()` 从插件 fiber 调 `ctx.tools.restrict()` → 必抛 `requires a scoped context`，异常被 `catch {}` 吞掉 = **静默不生效**。配置描述里那句「falls back to off when the host does not expose agent-scoped tool restriction」就是这个坑的自我说明。

处方：

1. 注册面静态化：34 个名字常驻，判定全部下沉 `when`；`reapply()` 只服务**配置级**封印（`toolBrowse` / `toolExtended` / `escape` / `judge`），不再因「活动」反注册。
2. 活动状态换成 `activeSessions: Set<string>` + `sessionDepth: Map<sessionId, number>`，读的时候只读本节。
3. 删掉 `tryRestrictSession` —— 它的语义由 `when` 承接，留着就是第二条真相。
4. doctor 输出每会话 `{depth, unlocked, live, sealed}`，替代「读日志猜」。

### 5.2 `mcp-registry`：全局 catalog 当 per-session 目录

- `catalog` 是单个全局 `Map`；`discover(scope)` 遍历它而不看该 scope 的注册面 → 会话 B 列出会话 A 折过的 schema（**L2 泄漏 + 无用 token**）。
- `activate()` 只查全局 catalog，不校验「这个名字对当前会话可见吗」。

处方：

1. `catalog` 按 scope 建索引，`discover` 只列本 scope 已注册的；
2. `activate` 前做一次可见性校验；
3. guide 段（「如何进入」的散文）要**同源**于可见性——否则模型照着 prompt 反复试调被封印的工具，浪费的轮次比省的 token 还贵。

---

## 六、审计清单（可直接照跑）

### 6.1 代码面

- [ ] 所有工具的 `register` 都是**单次静态**，没有任何 `dispose`（反注册）路径服务于「空闲封印」。
- [ ] 门控状态的 key 是 `sessionId`，不是模块级 `boolean`；没有 `max…()` 这类跨会话取最大。
- [ ] `restrict()` 的调用点全部拿的是 `agent.ctx`；没有从插件 `ctx` 调。
- [ ] 每个 `restrict({deny})` 名单都与 `ctx.tools.schemas(agent)` 求过交。
- [ ] 谓词整体 `try/catch`，异常 `return true`。
- [ ] prompt 里的「你可以用 X」段落，只在 X 可见时注入，且 ≤ 3 行。
- [ ] `delegationDepthOf()` 读 header，不读 `agent/created.source`。
- [ ] 有 `entryGateOff` 逃生阀（默认关=直通，与改造前完全一致）。
- [ ] 配置字段全部 `.volatile()` + schema `.default()`，设置页自动可见。

### 6.2 行为面（同一进程内跑，单会话测试抓不到泄漏）

- [ ] 冷会话 A：`live` 只含 core 与 eager 面；schema 总量符合预期。
- [ ] A 解锁后，**新开**会话 B：`live` 仍是冷启动那套（L2 不泄漏）。
- [ ] A 派生子代理：子代理 `live` 只含 core + `subagentAllow`（L3 不泄漏）。
- [ ] 子代理跑到第一步时门控已生效（监听串行的证据）。
- [ ] `resume` A：grant 为空但入口工具仍在，模型能自救。
- [ ] `live + sealed == 注册总数` 恒成立（没有名字被反注册）。
- [ ] PTC / 嵌套派发实测通过（带 `when` 的注册在没有 `toolSet` 时 `executable()` 返回 `undefined`，内层派发可能被判 `UNKNOWN_TOOL`）——实测前不要宣称「PTC 兼容」。

---

## 七、与其它文档的关系

| 想知道 | 去哪 |
|---|---|
| `when` / `restrict` / scope 在宿主里怎么实现的 | `dsh-host-internals`（12 篇子系统解读） |
| 跨宿主版本 `when`/`restrict`/`header` 能力差异、拒载 | `compatibility-guide.md` · `../skills/dsh-plugin-peer-adapt` 症状路由表 |
| 让 `entryGateOff` / `subagentAllow` 出现在设置页 | `settings-seat-017-recipes.md` · `settings-seat-pinning.md` |
| 「很多条 / 很长一段」的资源控制（与本篇正交） | `execution-scale-ledger-case.md` |
| MCP 侧 on-demand 装载的宿主实现 | `dsh-host-internals` 的 mcp-client 分片 |

---

## 八、维护

锚点随宿主 `packages/core/tools`、`packages/subagent`、`packages/mcp` 变动。升 rc 后重跑：

```sh
grep -rn "both declarations and dispatch"     <ws>/deepseek-harness/packages/core/tools/src/contracts.ts
grep -rn "requires a scoped context"          <ws>/deepseek-harness/packages/core/tools/src/index.ts
grep -rn "export function delegationDepthOf"  <ws>/deepseek-harness/packages/subagent/subagent/src/depth.ts
grep -rn "SessionStartSource ="               <ws>/deepseek-harness/packages/core/agent/src/runtime-types.ts
```

四条全部命中，本篇事实对当前基线成立；未命中段落加「⚠ 待重新核实」。
