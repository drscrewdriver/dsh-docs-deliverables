# DSH 0.2.3-alpha.1 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.3-alpha.1`（`d98f5d685192`，2026-11-22 00:45 +08，PR #8945）
> **npm 状态**: 发布 2026-11-22T03:45Z 挂 `alpha` 标；同日 alpha.2（09:57Z）即接掌 `alpha` 通道——**本版占 `alpha` 约 6 小时**；`latest`/`next` 未动（仍 0.2.2-rc.5，稳定通道在 0.2.2 线尾）
> **性质**: **0.2.3 线开线·跨线重组车**——主干积累整体进线（原七轮观察的「master 领先 rc.5 5537 files、18 新包」在研树兑现），包结构 47 处重组 + Node 地板抬升 + seams 重写；**另有 55 篇官方指南整批落地，其中的 API 断裂面（Cordis 4.x 七项、客户端 CSS 类名换代、工具面换代等）比包结构重组对插件作者影响更大**（见 §0）；闸门 blob 跨线保持
> **统计**: 7260 files changed, +302,202 / −83,093（vs 0.2.2-rc.5）——其中 415 个 package.json 版本行，**实质 6845 文件**（commit 数浅克隆 graft 下不可考）

---

## 关键事实

| 面 | rc.5 → alpha.1 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff（blob `2e4ca5736a77`，跨线保持）**——0.2.2 全线 + 0.2.3 双 alpha 八 tag 同一 blob，装载判据不变 |
| `docs/capability-seams.md` | **重写 +89/−26**（blob `810ff60c1509`→`34eb7e70c70a`）——新缝族进门，见核心变更 §2 |
| `docs/persistence-catalog.md` | **+473/−203**（blob `33d9aa439563`→`331cf9e566f0`）——**五类 event SHA 重算=载荷形状变化**，见核心变更 §3 |
| `slot-catalog.ts` | **换 blob**（`617b47fe2f29`→`499e54817fd3`）：**新槽 `conversation.chat.aside`**（single/session，transcript 旁 occupant，`--dsh-chat-aside-gutter` 变量）+ context-menu keyDomain 增 `reference.addToChat`（新 occupant `client-ui-reference`） |
| `SESSION_FORMAT_VERSION` | 保持 4（`session/src/types.ts:90`） |
| `packages/llm/llm/src/error.ts` | **零 diff**（blob `4714f4ee07b0`）——无新错误码 |
| 根 `engines.node` | **`>=24.9.0` → `^24.22.3 \|\| >=26.13.1`**（undici 2026-11 安全修复驱动） |
| `vendor/` / `pnpm-lock.yaml` | 换 blob（跨线必然） |
| 包结构 | **47 处包级 package.json 变动**（`--no-renames` 记 +35 / −12，含 10 处改名；总数 383 → 406，净 +23），含整个 `connector/` 新域，见核心变更 §1 |
| `packages/bundle/base/cordis.patch.yml` | **+15/−4**：+`deepseek-auth`/`cli-account`/`upstream-skills` 三服务、−`tool-working-directory`；plan-mode 措辞微调 |
| `docs/upgrade-guide/` | **145 → 200 篇（+55）**（主干积累的 55 篇整批进线，挂在 `v0.2.2-rc.1`（5）/`rc.2`（13）/`rc.3`（21）/`rc.4`（2）/`rc.5`（14）五个目录；本车自挂 0 篇——Node 指南在 alpha.2 才落地）。**⚠ 这 55 篇才是本车真正的作者面向内容**，见核心变更 §0 |

**探针**：14 键计数串本轮未复跑（口径命令未随文档归档，实测对不上存档值）——**记为未核实项**，以本表 blob 级复核为准；下轮同步前先在 rc.5 上重校准口径再跑三列对比。

---

## 核心变更：结构重组 + Node 地板 + 认证/连接器缝族 + **55 篇指南整批进线**

### 0. 55 篇官方指南：本车最被低估的一面（2026-11-27 补）

初版本篇按「包结构 / 缝表 / 持久化 / Node」四层建档，**漏了指南这一层**——而它恰恰是作者面向断裂面最密集的地方。

| 项 | 实测 |
|---|---|
| 篇数 | 145 → 200（**+55**，初版误记 54） |
| 目录分布 | `v0.2.2-rc.1`（5）/ `v0.2.2-rc.2`（13）/ `v0.2.2-rc.3`（21）/ `v0.2.2-rc.4`（2）/ `v0.2.2-rc.5`（14）——**五个目录，初版误记为只挂 rc.2/rc.5 两个** |
| 落地边界 | **全部在本车（alpha.1）落地**。指南目录名 = 变更所属版本 ≠ 落地版本；alpha.2 只补 1 篇（`node-24-22-3`） |
| 内容性质 | 不是补充说明，是**API 断裂面清单**（见下表） |

其中对插件作者影响最大的五族（技能侧已归并为 `VD-022-023-08..14`）：

| 族 | 代表指南 | 本车实测 |
|---|---|---|
| **Cordis 4.x 内部 API 换代** | `rc.2/cordis-root-and-intercept-metadata` | `ctx.root` → `ctx[Context.root]`、`Service.config`→`.metadata`、`resolveConfig`→`resolveIntercept` 等**七项**；`symbols.root` 命中 rc.5=0 → 本车=3 |
| **包导出面清理** | `rc.1\|rc.2/package-export-cleanup` | 七个包子路径删除（`/brand`×5、`/presentation`、`/search`）；`rankByName` 移除 |
| **客户端 UI + CSS 换代** | `rc.2/client-module-metadata`、`rc.3/settings-section-plugins-page` | 类名 `_<local>_<hash>`→`<hash>_<local>`、`data-plugin-css`→`data-plugin`+`data-path`；`settings.plugins.tab` 与两包删除；jobs/subagent/forge 迁 session panel |
| **工具面换代** | `rc.3/working-directory-tool-removed`、`rc.5/list-agents-capacity` | `working_directory` 工具与包删除、`create_worktree`→`enter_worktree`、新增 `exit_worktree`、`list_agents` 返回 `{capacity,agents}`、office 三 skill→一 |
| **错误模型体系化** | `rc.1/web-fetch-transport-error-codes` 等 | `SkillError`+`SKILL_INVALID_DEFINITION` 命中 rc.5=7→本车=64；工具与 web 错误码分类化 |

**方法论教训（已写进 `dsh-version-docs-sync`）**：原来那套建档骨架（数据源 → 零 diff 表 → 包结构/缝表/持久化分层）**没有「官方指南」这一栏**。而指南是唯一由官方自己写下的"变更清单"——漏读它等于漏掉一整层作者面向断裂面。已确认：**包结构重组只影响 import 内部包路径的少数插件，而 Cordis API 与 CSS 类名换代影响面大得多。**

### 1. 组合层：包结构 47 处重组

- **新 `connector/` 域 9 包**：`cli-account`、`dingtalk`、`feishu`、`linear`、`notion`、`tencent-docs`、`tencent-meeting`、`wecom`、`upstream-skills`——CLI app 插件生态（vendor CLI + 账户 + 上游技能）整域进线。
- **experimental UI/推荐包转正**：`action-cards`→`interaction/action-cards`、`client-ui-action-cards`→`client/ui-action-cards`、`creation-recommendations`→`extensions/creation-recommendations`、`plugin-recommendations`→`extensions/plugin-recommendations`、`client-ui-creation-recommendations`→`client/ui-creation-recommendations`、`client-ui-plugin-recommendations`→`client/ui-plugin-recommendations`。
- **凭据域迁址**：`credentials/deepseek-account` → `account/{deepseek-account,deepseek-auth}`。
- **host 认证双包**：`host/authentication-token`、`host/authentication-desktop`（连接认证提供方）。
- **其他新增**：`client/{config,remote-connection,script-realm,script-realm-iframe,ui-connector-account,ui-session-panel,ui-session-status}`、`session/session-persistence-sqlite`、`session-query/tool-session-list`、`mcp/mcp-account`、`util/text-search`、`experimental/{cua-mcp,cua-windows,forge-gitlab,timeline}`。
- **删除**：`session/tool-working-directory`、`client/ui-settings-plugins`、`client/ui-settings-plugin-inventory`、`experimental/{action-cards,client-ui-action-cards,client-ui-creation-recommendations,client-ui-plugin-recommendations,creation-recommendations,personalized-recommendations,plugin-recommendations,ptc-runtime-python}`。
- base 组合对应 +`deepseek-auth`（"DeepSeek model routes and web providers ask this service for the API key or the account sign-in of each request"）/+`cli-account`/+`upstream-skills`（"adds nothing to a composition until one registers"）、−`tool-working-directory`。
- **slot +1**：`conversation.chat.aside`（single/session——transcript 旁的 Session 级 occupant，如 summary panel；发布 `--dsh-chat-aside-gutter` 自定义属性）+ context-menu keyDomain 新占 `reference.addToChat`（occupant `client-ui-reference`）。

### 2. 缝层：capability-seams 重写（+89/−26）

新缝（blob 对比实测）：

| 缝 | 语义 | 伴生包 |
|---|---|---|
| `ctx.deepseekAuth` | DeepSeek 请求认证（API key 或账号登录） | `account/deepseek-auth` |
| `ctx.cliAccounts` | CLI app 插件的 vendor CLI 与账户 | `connector/cli-account` |
| `ctx.connectorAccounts` | Plugins 页 connector 账户 | `client/ui-connector-account` |
| `ctx.cuaPrograms` | Computer Use 程序环境 | `experimental/cua-mcp` |
| `ctx.sessionStatus` | Host Session 读取记录 | `client/ui-session-status` |
| `ctx.upstreamSkills` | CLI app 插件上游技能（注册前零动作） | `connector/upstream-skills` |
| `ctx.mcpAccounts` / `ctx.mcpClientHost` | MCP 连接器账户 / MCP client host | `mcp/mcp-account` |
| `ctx.remoteConnection` | Remote browser login | `client/remote-connection` |
| `ctx.connection.authentication` | 连接认证提供方注册表 | `host/authentication-{token,desktop}` |

删除节点：`tool-working-directory`、`ui-settings-plugin-inventory`；`api-workspace-files`/`workspace-changes`/`api-terminal-controller`/`file-reference-local`/`tool-skill`/`agent-instructions`/`tool-lsp` 为表内归组移动（包本体未删）。

### 3. 请求契约：persistence-catalog +473/−203，五类 event SHA 重算

**SHA 重算 = 该 event 的持久化载荷形状变化**（catalog 的类型哈希机制）：

- `event:user/message`、`event:system/message`、`event:developer/message`
- `event:agent/inbox/spliced`、`event:session/title-llm-request`

新增承认：`event:workspace-root/change`、`event:action-cards/decision`（log-only 节）。`packages/core/session/src/types.ts` 的 Sources 行号 439/447/470/506 → 446/454/477/513（源码漂移佐证）。

### 4. 运行时：engines.node 地板抬升

根 `package.json`：`>=24.9.0` → **`^24.22.3 || >=26.13.1`**。官方指南（alpha.2 落地的 `v0.2.3-alpha.1/node-24-22-3/`）说明动因：这两个版本是首批捆绑含 2026-11 undici 安全修复的 Node。影响 npm 安装、源码检出、Python SDK 的 `DSH_RUNTIME_MODE=node` 开发载体；**打包桌面应用与 SDK 捆绑可执行文件自带 24.22.3 运行时，不受影响**。伴生：a.2 把三处 v8 ignore 注释口径统一为 "supported Node releases use v2; the v1 adapter serves Node before 24.12, below the supported floor"（ptc-runtime-node `vm-modules.ts`、app-boot `resolver.ts`、boot/hmr `package-manifest.ts`）。

### 5. 设置页：**有实质变化**（初版误记「无实质变化」）；locale：未发现键改名

**设置面（有变化，初版漏记）**：

- `settings.plugins.tab` 槽**从 slot-catalog 删除**（rc.5 存在 → 本车不存在）；
- `dsh-client-ui-settings-plugins` 与 `dsh-client-ui-settings-plugin-inventory` **两个包删除**；
- 官方指南 `docs/upgrade-guide/v0.2.2-rc.3/settings-section-plugins-page/` 明确：Settings→内置插件页取消，
  Settings→插件 改开 Plugins 页；`settings.section` 条目仍进 Settings，且在 Plugins 页对应 bundle 行/页也出现；
  在 Plugins 页上 `close()` 只回上一视图、不关 Settings。
- 迁移：`settings.plugins.tab` 贡献 → 迁 `settings.section` 页或 Plugins 页槽（如 `plugins.bundle.config`）。
- 已在包结构删除清单里列出这两个包，但**其插件作者影响（自带设置页 tab 消失且不报错）初版没写**，现补。

**错误码面（口径要精确）**：`packages/llm/llm/src/error.ts` **确实零 diff**（无新 LLM 错误码）；
但本车**新增了 `packages/skill/skill/src/error.ts`**，把 `ctx.skills` 的 provider 校验错误从
`TypeError`/`Error` 改为 `SkillError` + `SKILL_INVALID_DEFINITION`——「无新错误码」只对 LLM 面成立，
对技能面**是错的**（技能侧命中共 7→64）。

**locale**：本轮未发现 locale 键改名/删除（14 键探针串未复跑，见未核实项）。

### 6. 🟡 侧栏面板行：每行多一个无条件 trailing 槽（布局副作用，2026-12-16 补）

本车把 `sidebar.panel.trailing` 槽落进**每一个**面板行（`SidebarRoot` 的 `PanelRow`）：title 之后无条件渲染 `span._panelTrailing`（无 occupant 也渲染），行按钮同时获得 `aria-describedby`。这不是「多一个可选槽」，而是**行内 flex 布局的实质变化**：

| 面 | 宿主行为（0.2.3-alpha.1 起） |
|---|---|
| 行内新节点 | `button._panelRow` 内恒有 `span._panelTrailing`（glyph + title 之后） |
| 自由空间分配 | `.panelTrailing{flex:none;display:inline-flex;align-items:center;margin-left:auto}` —— auto margin **先于** `justify-content` 吃掉全部剩余空间 |
| 空槽保留位 | `@media (hover:hover)` 下 `.panelEntryWide .panelTrailing{justify-content:flex-end;min-width:31px}`（设备能力查询，桌面常驻，不是 hover 态） |
| 宽栏行右内边距 | 同一媒体查询把 `.panelEntryWide .panelRow{padding-right:7px}`（0.2.2 静态值 **38px**）→ `end` 对齐时内容落在 28px 绝对定位 unpin 控件下方 |
| hover/focus 换让 | 有 unpin 的 entry 在 hover/focus 时把 trailing `opacity:0`，unpin 在行尾现身 |
| 36px rail | `.collapsed .panelTrailing{position:absolute;right:5px;top:5px}` 变图标右上角角标；rail 行**没有** `_panelEntryWide` 类 |

**后果**：给 `button._panelRow` 写 `justify-content`（或行内间距、或 `:empty` 行样式）的 client 插件，**居中/右对齐只对没有该 span 的「更多」行生效**；其余行被 auto margin 顶回左端，且 `end` 档的新内边距会让标签被 hover 现身的 unpin 压住。**tsc 不报错、控制台不报错**。落卡 `VD-022-023-31`（技能侧），先例仓 `dsh-sidebar-fold` 0.1.34。

**处方**：trailing 线上无条件清 `margin-left:0` + `min-width:0`（**不要**用 `:empty` 判空，理由见 alpha.3 篇 §6）；规则按 `_panelEntryWide` 收口（rail 不吃）；`end` 档把宽栏行 `padding-right` 钉回 38px。判断线：`document.querySelector('button[class*="_panelRow"] [class*="_panelTrailing"]')` 结构优先，`window.__DSH_BOOT__.release.version`（≥0.2.1-alpha.4）≥ `0.2.3-alpha.1` 兜底。

---

## 行为对照（默认组合、无已存选择）

| 面 | rc.5 | alpha.1 |
|---|---|---|
| Node 版本要求 | `>=24.9.0` | **`^24.22.3 \|\| >=26.13.1`**（旧 24.x/26.x 拒装） |
| DeepSeek 认证 | API key / 账号态散在各消费方 | **`ctx.deepseekAuth` 统一服务**（base 组合默认挂载） |
| 会话工作目录 | `tool-working-directory` 包 | **删除**（`working-directory` 服务保留，工具侧整并） |
| 持久化 user/system/developer message | 旧 SHA | **载荷形状变化（SHA 重算）**——读写两侧都升级时透明；跨版本混读需自查 |
| 插件装载判据 | 闸门 blob `2e4ca5736a77` | **同一 blob——判据不变** |
| 设置页自带 tab | `settings.plugins.tab` + 两个设置页包 | **槽与包全删**，tab 静默消失；迁 `settings.section` 或 Plugins 页槽 |
| 客户端 CSS 类名/样式属性 | `_<local>_<hash>`、`style[data-plugin-css]` | **`<hash>_<local>`、`style[data-plugin][data-path]`**（选择器全需改） |
| 侧栏面板行内容槽 | `button._panelRow` 只有 glyph + title 两个 flex 子项 | **每行多一个无条件 `span._panelTrailing`（`margin-left:auto`；wide 设备 `min-width:31px`；hover 块把 `_panelEntryWide .panelRow` 右内边距 38px→7px）** |
| Cordis 内部 API | `ctx.root`、`Service.config`、`resolveConfig` | **`ctx[Context.root]`、`Service.metadata`、`resolveIntercept`**（七项换代） |
| 模型工具面 | 有 `working_directory`、`create_worktree`、`cordis_inspect_list` | **均删除/合并**；新增 `exit_worktree`；`list_agents` 返 `{capacity,agents}` |

---

## 对插件作者的即时含义

1. **装载判据零变化**：闸门 blob 跨线保持——未列 `0.2.3-alpha.1` 的枚举式 `engines.dsh` 清单在 alpha.1 宿主**仍拒载**（枚举需加行），caret `^0.2.2-alpha.1` / `>=0.1.0-rc.8 <0.3.0-0` 天然命中。
2. **宿主运行环境钉版要跟**：CI/容器/源码检出把 Node 钉在 `>=24.9.0` 区间旧值的部署会撞 `engines.node` 拒装——升到 24.22.3+ 或 26.13.1+。
3. **包结构重组主要影响「对上游包路径」的引用**：插件若 import 宿主内部包路径（非公开契约）需按 §1 对照表迁址；走公开缝（`ctx.*`）的不受影响。
4. **新缝全为加性**：`ctx.deepseekAuth`/`ctx.cliAccounts` 等 10 缝不删旧缝，未使用新能力的插件无需动作；做 DeepSeek 相关集成的插件可改从 `ctx.deepseekAuth` 取认证态。
5. **五类 event 载荷形状变化**：直接解析 user/system/developer message 持久化 JSONL 的工具（如会话恢复器、token 统计器）在跨版本数据上要按 SHA 分支处理。
6. **`ui-settings-plugins`/`ui-settings-plugin-inventory` 删除**：依赖这两个客户端挂载点的插件界面需迁到新位（`ctx.connectorAccounts`/Plugins 页域）。
7. **新槽 `conversation.chat.aside` 可注入**：要在 transcript 旁挂 Session 级面板（summary/进度类）的插件有了官方席位——single 席位，先到先得；不使用者零动作。
8. **⚠ 读 `ctx.root` 的插件会静默坏**：本车换成 Cordis 4.x，`ctx.root` 属性删除、改 `ctx[Context.root]` 符号键。JS 半拿 `undefined` 且**不报错**，TS 半编译期断。同一批还有 `Service.config`→`.metadata`、`resolveConfig`→`resolveIntercept`、`mergeIntercept`、`symbols.decorator`、`inject` 优先级反转、`isolate` 不回落——共七项（详见技能卡 `VD-022-023-08`）。
9. **⚠ 客户端 CSS 选择器全需改**：类名从 `_<local>_<hash>` 变 `<hash>_<local>`，样式元素属性从 `data-plugin-css` 变 `data-plugin`+`data-path`。以类名或 `style[data-plugin-css]` 为锚的 e2e / 用户脚本 / 样式覆盖**全部假阴性**。样式归属也从"模块 factory 自己插"改为"renderer 统一装"（`meta.stylesheets`）（详见 `VD-022-023-10`）。
10. **⚠ 设置页自带 tab 会静默消失**：`settings.plugins.tab` 槽与两个设置页包删除，迁移见 §5（详见 `VD-022-023-10`）。
11. **⚠ 模型工具名有增删并**：`working_directory` 与 `create_worktree` 删除、`cordis_inspect` 合并、新增 `exit_worktree`、`list_agents` 返回形状变——prompt / skill / 评测集里提到这些工具的都要改（详见 `VD-022-023-11`）。
12. **⚠ 侧栏行内多了一个 trailing 槽：给行写 `justify-content` 只对「更多」行生效**：alpha.1 起 `PanelRow` 内无条件渲染 `span._panelTrailing`，其 `margin-left:auto` 先吃掉全部自由空间；'end' 档还会撞上被压窄到 7px 的行右内边距。**按 `_panelEntryWide` 收口、清 auto margin 与 31px 保留位、把 `end` 档 `padding-right` 钉回 38px**（详见 `VD-022-023-31`）。

---

## 未核实项

1. **14 键探针串未复跑**：`installSection=3` 等存档值的产生命令未随文档归档，本轮 grep 复现（行数口径=8、文件数口径=5）均对不上存档值（3）——不编数，整串记 PENDING，下轮先校准口径。
2. ~~54 篇补挂指南的逐篇主题未读~~ → **2026-11-27 已核**：实际 **55 篇**（初版数错 1），分布在 `v0.2.2-rc.1`(5)/`rc.2`(13)/`rc.3`(21)/`rc.4`(2)/`rc.5`(14) **五个目录**（初版误记为两个）。已读并成卡 30 篇（五族见 §0 与 §5），归并为技能卡 `VD-022-023-08..14`；剩余 25 篇（CUA 6 / Forge 3 / 其它 16）按 description 归类未读正文。
3. `connector/` 域 9 包与 `host/authentication-*` 的公开 API 面未逐包审（本车只确认缝表注册与包存在性）。
4. `persistence` 五类 event 的载荷 diff 逐字段未列（以 SHA 重算事实 + types.ts 行号漂移佐证，具体字段差异待读 `types.ts:439-513` 区段）。
5. 发布节奏：alpha 通道同日双车（03:45Z→09:57Z）、`latest`/`next` 未动的官方动因未说明。

---

## 复核命令

```bash
git fetch https://github.com/deepseek-ai/deepseek-harness.git tag dsh-v0.2.3-alpha.1 --no-tags --depth=1

git diff --shortstat dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.1                                  # 7260 / +302202 / -83093
git diff --numstat dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.1 | grep -vc 'package\.json$'        # 6845 实质文件
git rev-parse dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.1:packages/boot/app-boot/src/plugin-compatibility.ts  # 同 blob 2e4ca5736a77（注意双参数逐 tag 跑）
git rev-parse dsh-v0.2.3-alpha.1:docs/capability-seams.md                                # 34eb7e70c70a（rc.5 为 810ff60c1509）
git diff dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.1 -- docs/capability-seams.md | grep -c '^+'   # 新缝族（+89）
git diff dsh-v0.2.2-rc.5 dsh-v0.2.3-alpha.1 -- docs/persistence-catalog.md --shortstat   # +473/−203
git show dsh-v0.2.3-alpha.1:package.json | grep -A2 '"engines"'                          # node: ^24.22.3 || >=26.13.1
git ls-tree -r --name-only dsh-v0.2.3-alpha.1 -- packages | grep -E '^packages/[^/]+/[^/]+/package\.json$' | wc -l
git show dsh-v0.2.3-alpha.1:packages/core/session/src/types.ts | grep -n 'SESSION_FORMAT_VERSION ='  # :90 恒 4
git ls-tree -r --name-only dsh-v0.2.3-alpha.1 -- docs/upgrade-guide | grep -c 'guide\.md$'  # 200（rc.5 为 145）
# 指南增量分布（本车 +55 篇，五个目录）
comm -13 <(git ls-tree -r --name-only dsh-v0.2.2-rc.5 -- docs/upgrade-guide | grep 'guide\.md$' | sort) \
         <(git ls-tree -r --name-only dsh-v0.2.3-alpha.1 -- docs/upgrade-guide | grep 'guide\.md$' | sort) \
  | sed 's|docs/upgrade-guide/||;s|/.*||' | sort | uniq -c     # 5 rc.1 / 13 rc.2 / 21 rc.3 / 2 rc.4 / 14 rc.5 = 55

# 本车新增技能错误模型（llm/error.ts 零 diff 但技能面新增）
git ls-tree dsh-v0.2.3-alpha.1 packages/skill/skill/src/error.ts   # 有
git ls-tree dsh-v0.2.2-rc.5  packages/skill/skill/src/error.ts     # 空（本车新增）
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json         # alpha=0.2.3-alpha.2（a.2 已接掌）；latest=next=0.2.2-rc.5
```

---

## 时间线定位

- 0.2.3 线：**`alpha.1`（2026-11-22，本车，线首；占 `alpha` 约 6 小时）** → [`alpha.2`](../v0.2.3-alpha.2/README.md)（同日，现 `alpha`）。
- 七轮观察的「master 在研树（5537 files 领先、18 新包、seams 重写）」在本车整体进线——**主干观察兑现为版本事实**；本轮 master tip 与 alpha.2 同 commit，无新分叉。
- 本车是闸门 blob 第 7、8 个连续同 blob tag（0.2.2 全线 + 0.2.3 双 alpha）的起点：**跨线而闸门零换挡**——`engines.dsh` 时代（§25.2）的闸门在 0.3.0 前预计持续稳定，插件装载判据的重心完全落在宿主枚举串维护上。
