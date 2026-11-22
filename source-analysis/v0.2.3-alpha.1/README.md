# DSH 0.2.3-alpha.1 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.3-alpha.1`（`d98f5d685192`，2026-11-22 00:45 +08，PR #8945）
> **npm 状态**: 发布 2026-11-22T03:45Z 挂 `alpha` 标；同日 alpha.2（09:57Z）即接掌 `alpha` 通道——**本版占 `alpha` 约 6 小时**；`latest`/`next` 未动（仍 0.2.2-rc.5，稳定通道在 0.2.2 线尾）
> **性质**: **0.2.3 线开线·跨线重组车**——主干积累整体进线（原七轮观察的「master 领先 rc.5 5537 files、18 新包」在研树兑现），包结构 47 处重组 + Node 地板抬升 + seams 重写；闸门 blob 跨线保持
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
| 包结构 | **47 处包级 package.json 变动**（+31 包 / −16 包，含整个 `connector/` 新域），见核心变更 §1 |
| `packages/bundle/base/cordis.patch.yml` | **+15/−4**：+`deepseek-auth`/`cli-account`/`upstream-skills` 三服务、−`tool-working-directory`；plan-mode 措辞微调 |
| `docs/upgrade-guide/` | **145 → 200 篇**（主干积累 54 篇补挂 `v0.2.2-rc.2`/`v0.2.2-rc.5` 目录；本车自挂 0 篇——Node 指南在 alpha.2 才落地） |

**探针**：14 键计数串本轮未复跑（口径命令未随文档归档，实测对不上存档值）——**记为未核实项**，以本表 blob 级复核为准；下轮同步前先在 rc.5 上重校准口径再跑三列对比。

---

## 核心变更：结构重组 + Node 地板 + 认证/连接器缝族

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

### 5. 设置页/locale：无实质变化

`error.ts` 零 diff（无新错误码）；本轮未发现 locale 键改名/删除（14 键探针串未复跑，见未核实项）。

---

## 行为对照（默认组合、无已存选择）

| 面 | rc.5 | alpha.1 |
|---|---|---|
| Node 版本要求 | `>=24.9.0` | **`^24.22.3 \|\| >=26.13.1`**（旧 24.x/26.x 拒装） |
| DeepSeek 认证 | API key / 账号态散在各消费方 | **`ctx.deepseekAuth` 统一服务**（base 组合默认挂载） |
| 会话工作目录 | `tool-working-directory` 包 | **删除**（`working-directory` 服务保留，工具侧整并） |
| 持久化 user/system/developer message | 旧 SHA | **载荷形状变化（SHA 重算）**——读写两侧都升级时透明；跨版本混读需自查 |
| 插件装载判据 | 闸门 blob `2e4ca5736a77` | **同一 blob——判据不变** |

---

## 对插件作者的即时含义

1. **装载判据零变化**：闸门 blob 跨线保持——未列 `0.2.3-alpha.1` 的枚举式 `engines.dsh` 清单在 alpha.1 宿主**仍拒载**（枚举需加行），caret `^0.2.2-alpha.1` / `>=0.1.0-rc.8 <0.3.0-0` 天然命中。
2. **宿主运行环境钉版要跟**：CI/容器/源码检出把 Node 钉在 `>=24.9.0` 区间旧值的部署会撞 `engines.node` 拒装——升到 24.22.3+ 或 26.13.1+。
3. **包结构重组主要影响「对上游包路径」的引用**：插件若 import 宿主内部包路径（非公开契约）需按 §1 对照表迁址；走公开缝（`ctx.*`）的不受影响。
4. **新缝全为加性**：`ctx.deepseekAuth`/`ctx.cliAccounts` 等 10 缝不删旧缝，未使用新能力的插件无需动作；做 DeepSeek 相关集成的插件可改从 `ctx.deepseekAuth` 取认证态。
5. **五类 event 载荷形状变化**：直接解析 user/system/developer message 持久化 JSONL 的工具（如会话恢复器、token 统计器）在跨版本数据上要按 SHA 分支处理。
6. **`ui-settings-plugins`/`ui-settings-plugin-inventory` 删除**：依赖这两个客户端挂载点的插件界面需迁到新位（`ctx.connectorAccounts`/Plugins 页域）。
7. **新槽 `conversation.chat.aside` 可注入**：要在 transcript 旁挂 Session 级面板（summary/进度类）的插件有了官方席位——single 席位，先到先得；不使用者零动作。

---

## 未核实项

1. **14 键探针串未复跑**：`installSection=3` 等存档值的产生命令未随文档归档，本轮 grep 复现（行数口径=8、文件数口径=5）均对不上存档值（3）——不编数，整串记 PENDING，下轮先校准口径。
2. 54 篇补挂指南的逐篇主题未读（`v0.2.2-rc.2`/`v0.2.2-rc.5` 目录增量，对作者面向的影响待下轮按篇扫）。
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
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json         # alpha=0.2.3-alpha.2（a.2 已接掌）；latest=next=0.2.2-rc.5
```

---

## 时间线定位

- 0.2.3 线：**`alpha.1`（2026-11-22，本车，线首；占 `alpha` 约 6 小时）** → [`alpha.2`](../v0.2.3-alpha.2/README.md)（同日，现 `alpha`）。
- 七轮观察的「master 在研树（5537 files 领先、18 新包、seams 重写）」在本车整体进线——**主干观察兑现为版本事实**；本轮 master tip 与 alpha.2 同 commit，无新分叉。
- 本车是闸门 blob 第 7、8 个连续同 blob tag（0.2.2 全线 + 0.2.3 双 alpha）的起点：**跨线而闸门零换挡**——`engines.dsh` 时代（§25.2）的闸门在 0.3.0 前预计持续稳定，插件装载判据的重心完全落在宿主枚举串维护上。
