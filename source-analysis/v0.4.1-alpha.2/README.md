# DSH 0.4.1-alpha.2 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.4.1-alpha.2`（commit `361c7c02f1cdfd9afb63042cbbdf7f909d127754`）；npm 发布时间 `2027-01-01T10:23:36.334Z`（= 2027-01-01 18:23:36 +08）
> **npm 状态（2027-01-02 实测，钉 `--registry=https://registry.npmjs.org`）**: `alpha` = **0.4.1-alpha.2**、`latest` = `next` = **0.4.0-rc.2**
> **性质**: **0.4.1 线内维护车（alpha.1 → alpha.2，2033 files，tree 级精确）**——作者面向断裂收敛为 **primitives 导出 +3**（WebBlock 图片预览族）；**首个官方永久删除 API**（`IWorkspaces.deleteSession`，指南 `workspace-session-delete-client` 挂 `v0.4.1-alpha.1/` 目录、a2 车落地）；Cordis `4.3.1-alpha.1 → 4.3.1-alpha.3` 带 8 篇指南族（class dispatch / Component 改名 / fiber thenable / get 可见性 / listener disposer / symbol 注册表 / fiber.inject→setInject）；MCP instructions 超限改截断（`MCP_INSTRUCTIONS_TOO_LARGE` 移除）；web_search 图搜；新包 `dsh-file-lock`。
> **口径说明**: 本地 clone 是 blob:none + shallow 部分克隆；本 tag 经 `git fetch --depth=1 origin tag dsh-v0.4.1-alpha.2` 拉取。tree 级 diff（2033 files）精确；**行数 diffstat 未考**（全树 blob 懒取被禁）；受监视面 blob 按需单取。

---

## 关键事实

| 面 | alpha.1 → alpha.2 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，第 **24** 个连续同 blob tag）；上界 `<0.5.0-0` 保持；枚举式 `engines.dsh` 补 `0.4.1-alpha.2` |
| `SESSION_FORMAT_VERSION` | **保持 4**（零 diff） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1`（blob-only：根 package.json 仅 version 行 + 新脚本 `verify-cordis-internal-events`） |
| `docs/capability-seams.md` | **零 diff**（缝 149 不变） |
| `slot-catalog.ts` | blob 变、key 集不变（**163**，blob-only） |
| `ui-primitives/src/client/index.ts` | **导出 +3 / −0**（229 → **232**）：`webImagePreviews`、`WebSourceImageView`、`WebImagePreview`（WebBlock 图片预览族） |
| 包结构 | **460 → 461（+1 / −0）**：`util/file-lock`（`@deepseek-ai/dsh-file-lock`，跨进程互斥：POSIX flock / Windows named semaphore，holder 关闭或退出时内核释放） |
| `docs/upgrade-guide/` | **+12 / −0**（353 → **365**）：11 篇挂 `v0.4.1-alpha.1/` + 1 篇挂 `v0.4.1-alpha.2/`（`cordis-fiber-inject`） |
| `docs/tool-catalog.md` | **变**：web_search 增 `type`（`web`\|`image`）与 `image` 参数（图搜；3056 → 3094 行） |
| `settings` / `cordis-root` | blob 变、受监视事实未变（blob-only：`ctx.root` 形态不动） |
| `errors` / `persistence` / `plugin-manager-dom` / `locale` / `skill-seam` | **零 diff**（错误码 54、event 66、DOM 锚 578/629/861/866、locale 8 语、`ctx.skills` 不变）。⚠ `MCP_INSTRUCTIONS_TOO_LARGE` 移除**不在** errors 监视面（该面监视 `llm/error.ts`）——指南级核对 |
| vendor | **41 files**：cordis `4.3.1-alpha.1 → 4.3.1-alpha.3`（8 篇 cordis 指南对应） |

---

## 核心变更（按 12 篇官方指南）

| # | 指南目录 | 变化与迁移 |
|---|---|---|
| 1 | `v0.4.1-alpha.1/workspace-session-delete-client` | **官方永久删除 API**：`IWorkspaces` 增 `deleteSession(sessionId)`（resolve 被删会话列表，Host 拒绝/失败 reject `WorkspaceSessionDeleteError`）；`WorkspaceSnapshot`/`WorkspaceBaseline` 增必填 `capabilities`（`WorkspaceCapabilities.sessionDelete`）；`WorkspaceSnapshot` 增必填 `deletingSessionIds`。第三方实现/构造值（含测试替身）TS 拒收直至补齐；只读 `list` 的客户端不受影响 |
| 2 | `v0.4.1-alpha.1/api-session-removed-event` | `api-session/removed` 语义改为「会话对客户端已不存在」；storage 仍持有的 released 会话会以 `api-session/added` 重新列出 |
| 3 | `v0.4.1-alpha.1/cordis-class-dispatch` | Cordis class 在 function plugin 作为 effect 运行时构造；**`isConstructor` 导出移除** |
| 4 | `v0.4.1-alpha.1/cordis-component-type` | Cordis `Plugin` 类型与命名空间改名 **`Component`**；IM core 转出口 Cordis `Component` 类型 |
| 5 | `v0.4.1-alpha.1/cordis-fiber-failure` | fiber 以**精确抛出值** reject；disposed fiber 不再 rethrow 先前失败 |
| 6 | `v0.4.1-alpha.1/cordis-fiber-settle` | fiber 变 thenable：await `ctx.use()` resolve 插件实例、reject pending/disposed fiber；新增 `fiber.settle()` / `fiber.snapshot` |
| 7 | `v0.4.1-alpha.1/cordis-get-visibility` | `ctx.get(name)` 不再收第二参 `strict`，改按 property-access 可见性（provider 服务回自身 fiber/后代/injector） |
| 8 | `v0.4.1-alpha.1/cordis-listener-disposer` | listener 注册返回 **`Disposable<void>`**（原 boolean-returning disposer） |
| 9 | `v0.4.1-alpha.1/cordis-symbol-hosts` | 反射与插件注册表迁 **Context symbol keys**；旧 `ctx.reflect`/`ctx.registry`/`ctx.accessor`/`ctx.mixin` 留作 deprecated aliases |
| 10 | `v0.4.1-alpha.1/mcp-oversized-instructions` | MCP server instructions 超 `maxInstructionBytes` 改**截断**（原失败连接）；**`MCP_INSTRUCTIONS_TOO_LARGE` 码移除** |
| 11 | `v0.4.1-alpha.1/web-search-default-search-api` | 未配置 search provider 时 web search 走 DeepSeek Search API（每模型路由；原 DeepSeek 模型会话走 legacy Messages search） |
| 12 | `v0.4.1-alpha.2/cordis-fiber-inject` | 写 `fiber.inject` 的插件必须改 **`fiber.setInject()`** 替换服务依赖 |

（工具目录同步：web_search 增 `type: web|image` + `image` 参数——图搜入口。）

---

## 行为对照（alpha.1 / alpha.2）

| 操作 | 0.4.1-alpha.1 | 0.4.1-alpha.2 |
|---|---|---|
| Client 侧永久删除会话 | 无宿主 API（删除栈全在插件，如 dsh-manage-session） | **`IWorkspaces.deleteSession(sessionId)`**（+ `capabilities.sessionDelete` / `deletingSessionIds`） |
| `api-session/removed` | 原语义 | 「对客户端已不存在」；storage 持有的 released 会话经 `api-session/added` 重列 |
| await `ctx.use()` | — | resolve 插件实例（fiber thenable；`fiber.settle()`/`snapshot`） |
| listener 注册返回值 | boolean-returning disposer | **`Disposable<void>`** |
| `ctx.get(name, strict)` | 收 `strict` | 不收；按可见性 |
| 写 `fiber.inject` | 直接写 | **`fiber.setInject()`** |
| MCP instructions 超限 | 连接失败（`MCP_INSTRUCTIONS_TOO_LARGE`） | **截断**（码移除） |
| web_search | 仅网页 | `type: web\|image` + `image` 参数（图搜） |
| Cordis class 构造 | — | function plugin 作 effect 运行时构造；`isConstructor` 移除 |
| `Plugin` 类型 | `Plugin` | **`Component`**（IM core 转出口） |

---

## 数据面速查

- **primitives 导出 229 → 232（+3）**：`webImagePreviews`、`WebSourceImageView`、`WebImagePreview`
- **包 460 → 461（+1）**：`dsh-file-lock`（`packages/util/file-lock`）
- **指南 353 → 365（+12）**：11 篇 `v0.4.1-alpha.1/` + 1 篇 `v0.4.1-alpha.2/`
- **工具目录变**：web_search 图搜参数（数据层镜像基线冻结在 0.2.1-rc.4，未同步）
- **零 diff / blob-only**：闸门 blob（第 24 连续）、会话格式 4、缝 149、槽 163（blob-only）、engines.node 值、`ctx.root` 形态、errors/persistence/DOM 锚/locale/skill 缝
- **vendor**：cordis `4.3.1-alpha.1 → 4.3.1-alpha.3`（41 files）
- **npm 2027-01-02**：`alpha`=0.4.1-alpha.2、`latest`=`next`=0.4.0-rc.2

---

## 未核实项（PENDING，不编数）

- 真机/端到端未实测：本机无 0.4.1-alpha 宿主；deleteSession 行为、Cordis 8 篇指南语义只做指南文本 + 源文件级核对（deleteSession 已核 `client/model.ts` a1 零命中 / a2 :53/:55/:327）。
- 行数 diffstat 未考（partial clone 禁全树 blob 懒取）；file 级 2033 为 tree 精确值。
- `docs/upgrade-guide` 与 `tool-catalog` 镜像未同步（official-repo 镜像基线冻结 0.2.1-rc.4，按根 README 纪律等下一轮基线刷新）。
- `MCP_INSTRUCTIONS_TOO_LARGE` 移除未做源码级复核（errors 监视面外，指南级）。

---

## 复核命令

```bash
# 本地 partial clone（blob:none + shallow）：先拉 tag
git -C repos/deepseek-harness fetch --depth=1 origin tag dsh-v0.4.1-alpha.2
R=dsh-v0.4.1-alpha.1; T=dsh-v0.4.1-alpha.2
git -C $repo diff --name-only $R $T | wc -l                                   # 2033（tree 级）
git -C $repo rev-parse $T:packages/boot/app-boot/src/plugin-compatibility.ts  # 2e4ca5736a77…（第 24 连续）
git -C $repo diff $R $T -- packages/client/ui-primitives/src/client/index.ts   # +3 导出（:123/:125-126）
git -C $repo ls-tree -r --name-only $T -- packages | grep -c '/package\.json$'   # 461（$R: 460）
git -C $repo ls-tree -r --name-only $T -- docs/upgrade-guide | grep -c '/guide\.md$'  # 365（$R: 353）
git -C $repo show $T:packages/api/workspace-controller/src/client/model.ts | grep -n 'deleteSession\|deletingSessionIds\|capabilities'  # :53/:55/:327（$R 同路径零命中）
git -C $repo show $T:vendor/cordis/package.json | grep -m1 version  # 4.3.1-alpha.3
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json  # 2027-01-02：alpha=0.4.1-alpha.2 / latest=next=0.4.0-rc.2
```

---

## 时间线

- `2027-01-01 18:23:36 +08` — npm 发布 `0.4.1-alpha.2`（commit `361c7c02`）
- `2027-01-02` — 本页建档（基线 `dsh-v0.4.1-alpha.1`）；同日实测 npm：`alpha`=0.4.1-alpha.2、`latest`=`next`=0.4.0-rc.2
