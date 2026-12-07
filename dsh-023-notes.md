# DeepSeek Harness 0.2.2-rc.5 → 0.2.3-alpha.4 完整变更记录

> **范围**：基线 `dsh-v0.2.2-rc.5`（`9c2670d3bce5`，2026-11-18，现 `latest`/`next`）→ `dsh-v0.2.3-alpha.4`（`da0d9842537f`，2026-12-05，现 `alpha`），中间四个 tag：alpha.1 / alpha.2 / alpha.3 / alpha.4。
> **一句话**：四台车、四种性质（跨线重组 → 运行时统一 → 客户端换代 → 数据层拆包）；**装载闸门与 `SESSION_FORMAT_VERSION` 全程零换挡**，断裂全在包结构、客户端运行时、服务归属三处。
> **口径**：每节开头是「版本小计」单元（提交数 / 文件数 / ±行 / 实质文件 / 关键换挡）；数字全部来自 §七 的 git 命令，可逐条复跑。逐版四件套（核心变更/行为对照/未核实项/复核命令）见 `source-analysis/v0.2.3-alpha.{1,2,3,4}/README.md`，本篇只做**按线的版本小计与横向对照**，不重复细节。

---

## 版本节点完整序列

| 标签 | 日期（+08） | 提交 | 文件 | 行数 | 性质 | npm 通道 |
|---|---|---|---|---|---|---|
| `dsh-v0.2.2-rc.5` | 2026-11-18 | — | — | — | 0.2.2 线尾（搜索默认值换代车） | `latest`=`next`（至今） |
| `dsh-v0.2.3-alpha.1` | 2026-11-22 00:45 | 2343 | 7260 | +302,202 / −83,093 | **跨线重组车**（包 47 处、Node 地板、55 篇指南） | `alpha`（约 6 小时） |
| `dsh-v0.2.3-alpha.2` | 2026-11-22 16:50 | 5 | 488 | +806 / −707 | **运行时统一车**（四载体钉 Node，插件契约零变化） | `alpha` |
| `dsh-v0.2.3-alpha.3` | 2026-11-28 19:40 | 1150 | 6033 | +249,458 / −32,204 | **客户端换代车**（React 19、三包转动态包、新错误码） | `alpha` |
| `dsh-v0.2.3-alpha.4` | 2026-12-05 20:54 | 737 | 4005 | +141,102 / −30,538 | **Session 数据层拆包车** + Cordis 派发语义 | `alpha`（现值） |
| **0.2.3 线合计** | — | **4235** | **17,786**（含跨车重复） | **+693,568 / −146,542** | — | — |

> 四个 alpha tag 均为真实发布节点（npm `alpha` 逐车接掌），`latest`/`next` 全程停在 0.2.2 线尾——**按稳定通道装的部署不受本篇任何一条影响**。

---

## 一、0.2.2-rc.5 → 0.2.3-alpha.1（2343 提交）

### 版本小计

| 指标 | 值 |
|---|---|
| 提交 | **2343**（浅克隆 graft 下旧记「不可考」，完整克隆实测可得） |
| 文件 | 7260（其中 415 个 `package.json` 版本行，**实质 6845 文件**） |
| 行数 | +302,202 / −83,093 |
| 换挡 | 闸门 blob **零 diff**；`SESSION_FORMAT_VERSION` 4→4；`engines.node` **抬升**；`error.ts` 零 diff |
| 指南 | 145 → 200（**+55**，全部挂在 `v0.2.2-rc.1`~`rc.5` 五个目录） |

### 1. 包结构：`connector/` 新域 + experimental 转正 + 删三包

`packages/**/package.json` 总数 **383 → 406**：新 `connector/` 域 9 包（dingtalk/feishu/linear/notion/tencent-docs/tencent-meeting/wecom/cli-account/upstream-skills）、experimental 五个 UI/推荐包转正进 `client/`+`extensions/`、`credentials/deepseek-account` → `account/{deepseek-account,deepseek-auth}`、新增 `host/authentication-{token,desktop}`、`session/session-persistence-sqlite`、`mcp/mcp-account`、`util/text-search`、`experimental/{cua-mcp,cua-windows,forge-gitlab,timeline}`；删除 `tool-working-directory` / `ui-settings-plugin-inventory` / `ui-settings-plugins` + experimental 5 包。
**只影响 import 宿主内部包路径的插件**——走公开 `ctx.*` 缝的零动作。

### 2. 缝与持久化：seams 重写 + 五类 event 载荷重算

- `capability-seams.md` **+89/−26**：新缝 `ctx.deepseekAuth`、`ctx.cliAccounts`、`ctx.connectorAccounts`、`ctx.cuaPrograms`、`ctx.sessionStatus`、`ctx.upstreamSkills`、`ctx.mcpAccounts`、`ctx.mcpClientHost`、`ctx.remoteConnection`、`ctx.connection.authentication`。
- `persistence-catalog.md` **+473/−203**：新增 `event:workspace-root/change`、`event:action-cards/decision`；**`user/message`、`system/message`、`developer/message`、`agent/inbox/spliced`、`session/title-llm-request` 五类 event 的 SHA 重算 = 载荷形状变了**。直接解析持久化 JSONL 的工具（会话恢复器、token 统计器）必须按 SHA 分支。

### 3. 槽：新增 `conversation.chat.aside`

`slot-catalog.ts` 换 blob（`617b47fe2f29`→`499e54817fd3`）；key 集合 **116 → 131（+15）**——新槽 `conversation.chat.aside`（single/session）与 context-menu keyDomain 增 `reference.addToChat` 等扩项。

### 4. 环境地板：`engines.node`

`>=24.9.0` → **`^24.22.3 || >=26.13.1`**（2026-11 undici 安全修复驱动）。插件自身 `engines` 无需改；自建 CI/容器/源码检出必须跟。

### 5. 55 篇指南整批进线（本车真正的作者面向断裂面）

包重组只是目录搬家，**这 55 篇指南里的 API 换代才是会静默炸插件的东西**：Cordis 4.x 七项（`ctx.root` → `ctx[Context.root]`、`Service.config`、`resolveIntercept` 等）、七个包子路径删除、客户端 CSS 类名 `_<local>_<hash>` → `<hash>_<local>` 与 `data-plugin-css` → `data-plugin`+`data-path`、`settings.plugins.tab` 槽与两个设置页包删除、工具面换代（删 `working_directory`/`create_worktree`、增 `exit_worktree`、`list_agents` 返回 `{capacity,agents}`）。

### 6. 关键守恒

闸门 `plugin-compatibility.ts` blob `2e4ca5736a77` 向后一直延续到 alpha.4（共 11 个 tag 同一 blob）——**装载判据与本车无关**；`error.ts` 到 alpha.2 结束都零 diff。

---

## 二、alpha.1 → alpha.2（5 提交）

### 版本小计

| 指标 | 值 |
|---|---|
| 提交 | **5** |
| 文件 | 488（413 个 `package.json` 版本行，**实质 75 文件**） |
| 行数 | +806 / −707 |
| 换挡 | 闸门 / seams / persistence **与 alpha.1 同 blob**；`packages/` 实质仅 3 文件且全为注释 |

### 1. 四个分发载体钉死 Node

桌面 lock Node 24.21.0 → **24.22.3**、Electron 44.7.0 → **44.11.5**（原生 addon 0.1.9→0.1.10）、Python SDK 可执行文件改**钉死** `primaryLock.nodeVersion`、`scripts/run-gates.ts` 重闸从版本号推断改显式 `DSH_NODE_COMPAT_BUILD=1`、undici `^6/^7/^8` 三档钉安全版。

### 2. 指南 +1，挂错目录

`v0.2.3-alpha.1/node-24-22-3/` 三语，**挂 alpha.1 目录但本车才落地**——「指南目录名 ≠ 落地版本」的第一例。

### 3. 结论

**插件作者零动作**。本车只对自建 CI/打包链有感；「零行为变化」的口径已于 2026-11-27 修正为「运行时统一车：packages 零行为、构建工具实质变更」。

---

## 三、alpha.2 → alpha.3（1150 提交）

### 版本小计

| 指标 | 值 |
|---|---|
| 提交 | **1150** |
| 文件 | 6033（排 `package.json` 后 **5582 实质**，非 bump） |
| 行数 | +249,458 / −32,204 |
| 换挡 | 闸门 / `SESSION_FORMAT_VERSION` / `engines.node` 零 diff 或值不变；`error.ts` **+1 码** |
| 包 / 槽 / 指南 | 406 → 428（+22）、slot **+12 / −0**、指南 201 → 231（**+30**） |

### 1. 🔴 三包转 `immediately` 动态插件包：值导出从包根迁 `/client`

`@deepseek-ai/dsh-client-ui-primitives`、`-ui-slots`、`-ui-dockkit`：包根 `src/index.ts` 删除 → stub `src/index.js`（仅 `apply(){}`，是 immediately 行的空 Host 入口）；真实导出迁 `src/client/index.ts` → `lib/client.js`；`types` 迁 `lib/types/client/index.d.ts`；新增 `./client` export。
**断裂面**：从**包根 import 值**（组件/hook）的 client 插件 → Node 侧解析到空入口，运行期组件缺失/不渲染；**TS 类型面仍兼容**（root types 与 `/client` 同一份声明），所以 tsc 常过、跑起来才崩。`dsh-client-store` 不变。

### 2. 🔴 React 18 → 19

Web/Desktop 共享模块表 18.3 → 19.3，DSH 包按 `@types/react` 19.3 编译，**不再支持 18**：`ReactDOM.render`、`findDOMNode`、`unmountComponentAtNode`、`react-dom/test-utils`、字符串 ref、legacy context、函数组件上的 `defaultProps`/`propTypes` 在运行期抛错；ref 现为普通 prop；全局 `JSX` 命名空间消失。

### 3. 🔴 新错误码 `INVALID_TOOL_ARGUMENTS`

`error.ts` +1 / 0 删：pi-ai 路由返回「已完成但非法」的工具参数时，从 `MALFORMED_RESPONSE` 独立成该码，并进入默认重试表——**按错误码分支的观测/计费/重试插件要补分支**。

### 4. 🟡 内置 General Settings 行迁 group item 槽

`slot-catalog.ts` **+12 / −0**：新增 `settings.general.group` 及 5 个 `.item` 子槽等；用「旧 `settings.general.item` + 内置行 ID」做 shadow 的插件**不再遮蔽**，反而多出一条独立行。

### 5. 🟡 其余

seams +8/0（connectors/environments/im/piAiProviders/readAloud/sharedTexture/textToSpeech/tools.execute）；包 406→428（`tool-executor-{native,ptc}` → `tool-registry-*`、`tool-office` → `tool-document`）；指南 201→231（**+30，全挂 `v0.2.3-alpha.2/` 目录，落地在本车**）。

---

## 四、alpha.3 → alpha.4（737 提交）

### 版本小计

| 指标 | 值 |
|---|---|
| 提交 | **737** |
| 文件 | 4005 |
| 行数 | +141,102 / −30,538 |
| 换挡 | 闸门 blob 第 11 个连续同一、`SESSION_FORMAT_VERSION` 仍 4、`engines.node` 值不变、persistence **event 名集合未变** |
| 包 / 槽 / 指南 | 428 → 444（+16 / −0）、slot **+2 / −1**、指南 231 → 255（**+24**） |

### 1. 🔴 `dsh-session` 不再是插件

`@deepseek-ai/dsh-session` 退化为**纯类型/工具包**（无 `apply`、无默认导出）；服务提供者拆成新插件 **`@deepseek-ai/dsh-session-store`**（"the plugin that provides ctx.sessions"）。组合清单里写旧包 → 启动抛 `invalid plugin, expect function or object with an "apply" method`。`Session`/`SessionStore`/`SessionPreparation`/`foldSurface`/`canonicalHeader`/`headerEquals`/`validateSessionLog` 等可执行实现迁 `-store`；**`foldRequestHeader` 不是迁址而是删除**（全树零命中）。`/surface`、`/fork`、`/locale/*.json` 子路径删除 → `ERR_PACKAGE_PATH_NOT_EXPORTED`。

### 2. 🔴 Session 构造改走 `ctx.sessionData`

新增抽象服务包 `session-data` + 提供者 `session-data-persisted`。`Session.create`/`fromRestore`、`SessionStore.create/prepare/fork` 与四个 Options 类型全删。新形态：`ctx.sessionData.create`、`open(id,{mode:'write'|'read'})`、`ctx.sessions.prepare(data,opts)`、`parent.readonlyView().fork`、`Session.fromData(data,{mode:'create'|'restore'})`。未挂提供者 → AgentLoop 不加载、创建失败。

### 3. 🟡 空 `seed: []` 不再写 `session/end-seed`

显式空 seed 且无 fork 血缘时，seq 0 不再追加 `session/end-seed` → **后续事件 seq 全体 −1**。按固定 seq 或「第一条是 end-seed」定位的工具要改。

### 4. 🟡 Cordis 派发语义

`ctx.emit()` 改为**跑完全部监听器**并把同步异常聚成 `AggregateError`（`errors` 按监听器顺序）；promise rejection 只记日志；**当轮被移除的监听器不再执行**（emit/parallel/serial/bail/waterfall/events.dispatch 一致）。依赖「首错中断、后续不跑」的副作用要重审——现在一定会跑。

### 5. 🟡 槽 +2/−1 与 chat 渲染器

删 `conversation.session.panel.indicator`；新增 `conversation.chat.user-actions`、keyed `conversation.session.panel.activity.icon`。`conversation.chat.node` 渲染器改由槽 props 取 `usePresentation`，`PresentationInjected` 删除（`ChatNodeHookContext.usePresentation`、`ChatPresentationPolicy.programCallsOpen` 变必填 → tsc 断）。面板指示改走 `ctx.sessionActivities.registerSource`。

### 6. 🟡 工具父级令牌 / Remote 重排 / 外部依赖

- `ToolExecution.parent`/`ToolExecutionInput.parent`：token → **`{ token, environment }`**。
- Remote：`session.modelCatalog` → `models.catalog`、`session.initializeDefaultModel` → `models.initializeDefaultModel`、`session/*WorkspacePath*` → `desktopFiles/canOpen|open|applications`；`nativeOpen` 配置行从 `session-controller` 移到 `workspace-files`；`workspaceDesktop()` → `hostDesktop()`；messageFeedback 只认活会话，`feedback/committed` 删除。
- 依赖：pi-ai `1.3.0` → `1.8.0`（请求默认 7 条、413 → `CONTEXT_WINDOW_EXCEEDED`）；执行环境协议 `3` → `{major:1,minor:0}`（旧 daemon 报 `ENVIRONMENT_DAEMON_UPGRADE_REQUIRED`）；PTC 状态丢失走 `ptc-runtime/state-lost`（自定义 provider 调 `reportStateLoss(owner)`）。
- seams **+10/−1**：新增 `ctx.sessionData`/`sessionAutoResume`/`toolEnvironments`/`environmentOption`/`remoteConfig`/`sidechat`/`imConnector`/`imConnectorController`/`modelController`/`desktopFiles`，移除 `ctx.sessionFileReferences`。
- 包 428 → 444（+16/−0）：`boot/remote-config`、`client/ui-react`、`core/session-data`、`core/session-store`、`session/session-data-persisted`、`fs/fs-env`、`util/{bwrap,file-operations}`、`experimental/{client-ui-environment,client-ui-im-connector,im-connector,im-connector-lark,im-connector-qq,im-telegram-store,session-auto-resume,tool-environment}`。

---

## 五、0.2.3 线小计：跨四车的守恒面

| 面 | rc.5 | a.1 | a.2 | a.3 | a.4 | 判据 |
|---|---|---|---|---|---|---|
| 装载闸门 `plugin-compatibility.ts` | `2e4ca5736a77` | 同 | 同 | 同 | 同（**11 tag 连续**） | `git rev-parse <tag>:<path>` |
| `SESSION_FORMAT_VERSION` | 4 | 4 | 4 | 4 | 4 | `core/session/src/types.ts` |
| 根 `engines.node` | `>=24.9.0` | **`^24.22.3 \|\| >=26.13.1`** | 同 | 同 | 同 | 根 `package.json` |
| `error.ts` 错误码 | — | 零 diff | 零 diff | **+1**（`INVALID_TOOL_ARGUMENTS`） | 零 diff | `packages/llm/llm/src/error.ts` |
| `packages/**/package.json` 总数 | 383 | 406 | 406 | 428 | 444 | `git ls-tree -r --name-only <tag> -- packages \| grep -c 'package\.json$'` |
| slot key 数 | 116 | 131 | 131 | 143 | 144 | `slot-catalog.ts` 的 `key:` 集合 |
| 指南篇数 | 145 | 200 | 201 | 231 | 255 | `docs/upgrade-guide/**/guide.md` |
| 本车提交 | — | 2343 | 5 | 1150 | 737 | `git rev-list --count <prev>..<tag>` |

> **一句话读法**：**装载判据、会话文件框架、Node 地板三项全程守恒**，所以「装不上/会话打不开」类事故与这四个 alpha 无关；真正会炸的是 ①包路径与包根导出（a.1 删包、a.3 包根→`/client`）②服务归属与构造形态（a.4 `dsh-session`→`dsh-session-store` + `ctx.sessionData`）③客户端运行时（a.3 React 19）④事件派发/载荷（a.1 五类 SHA、a.4 `AggregateError`）。

---

## 六、插件作者时间线：什么时候必须动

| 你的插件用了 | a.1 | a.2 | a.3 | a.4 |
|---|---|---|---|---|
| 公开 `ctx.*` 缝 + `defineTool` | 零动作 | 零动作 | 零动作 | 零动作 |
| 从 `dsh-client-ui-primitives` 等**包根 import 值** | — | — | 🔴 改 `<pkg>/client`（tsc 照过） | — |
| 自带 React 18 副本 / 用 18 删除的 API | — | — | 🔴 迁 React 19 | — |
| 组合清单里写 `@deepseek-ai/dsh-session` 当插件 | — | — | — | 🔴 改 `dsh-session-store` |
| 用 `Session.create`/`fromRestore`/`SessionStore.create` | — | — | — | 🔴 改 `ctx.sessionData` + `Session.fromData` |
| 解析持久化 JSONL 的 message/inbox/title 事件 | 🔴 五类 SHA 分支 | — | — | 🟡 空 seed 时 seq −1 |
| 按错误码分类 `MALFORMED_RESPONSE` | — | — | 🔴 补 `INVALID_TOOL_ARGUMENTS` | — |
| 注入/消费 `conversation.session.panel.indicator` | — | — | — | 🟡 改 `registerSource` + `activity.icon` |
| shadow 内置 General Settings 行 | — | — | 🔴 改 group item 槽 | — |
| import 宿主内部包路径（`*/brand` 等） | 🔴 七个子路径删除 | — | 🟡 包改名 | — |
| 自带 `ctx.emit` 首错中断假设 | — | — | — | 🟡 改按 `AggregateError.errors` |

**Computer Use 专项**（官方 CUA skill = `guidance.ts` 系统提示段 `computer-use:dsh-cua` + `cua`/`cua_run_code` 工具面，四车逐版变化与 alpha.4 五篇指南）→ [plugin-framework/computer-use-skill-changes.md](plugin-framework/computer-use-skill-changes.md)。

**发版纪律**：枚举式 `engines.dsh` 每个 tag 一行（alpha 也换 runtime 字符串）；`caret`/有界区间免动；闸门 blob 未换挡 ≠ 可以不做适配（a.3/a.4 的断裂都在 blob 之外）。

---

## 七、复核命令

```bash
repo=E:/test/rewrite-agently/deepseek-harness
# 版本小计（逐车）
for r in "dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.1" "dsh-v0.2.3-alpha.1 dsh-v0.2.3-alpha.2" \
         "dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3" "dsh-v0.2.3-alpha.3 dsh-v0.2.3-alpha.4"; do
  set -- $r
  printf '%s -> %s | commits=%s | ' "$1" "$2" "$(git -C $repo rev-list --count $1..$2)"
  git -C $repo diff --shortstat $1 $2
done

# 守恒面
git -C $repo rev-parse dsh-v0.2.3-alpha.4:packages/boot/app-boot/src/plugin-compatibility.ts   # 2e4ca5736a77…
git -C $repo show dsh-v0.2.3-alpha.4:packages/core/session/src/types.ts | grep SESSION_FORMAT_VERSION
git -C $repo show dsh-v0.2.3-alpha.4:package.json | grep -A2 '"engines"'
for t in dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.{1,2,3,4}; do
  printf '%s packages=%s guides=%s\n' "$t" \
    "$(git -C $repo ls-tree -r --name-only $t -- packages | grep -c 'package\.json$')" \
    "$(git -C $repo ls-tree -r --name-only $t -- docs/upgrade-guide | grep -c 'guide\.md$')"
done

# 槽与缝（a.3 → a.4）
git -C $repo show dsh-v0.2.3-alpha.4:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts \
  | grep -o "key: '[^']*'" | sort -u > /tmp/slot-a4.txt
git -C $repo show dsh-v0.2.3-alpha.3:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts \
  | grep -o "key: '[^']*'" | sort -u > /tmp/slot-a3.txt
diff /tmp/slot-a3.txt /tmp/slot-a4.txt        # 期望 +2 / −1
diff <(git -C $repo show dsh-v0.2.3-alpha.3:docs/capability-seams.md | grep -o 'ctx\.[a-zA-Z][a-zA-Z0-9]*' | sort -u) \
     <(git -C $repo show dsh-v0.2.3-alpha.4:docs/capability-seams.md | grep -o 'ctx\.[a-zA-Z][a-zA-Z0-9]*' | sort -u)   # 期望 +10 / −1
```

> 逐版细节与本轮未核实项（a.4 未做装机冒烟、pi-ai 目录数字未重跑、14 键探针串 PENDING）见 `source-analysis/v0.2.3-alpha.4/README.md` §未核实项。

*最后更新：2026-12-07（0.2.3 线四车全覆盖；数字按完整克隆 `deepseek-harness`（46 tag）实测）*
