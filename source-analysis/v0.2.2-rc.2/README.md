# DSH 0.2.2-rc.2 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.2-rc.2`（`ddac96760b`，2026-11-11 10:32 +08，PR #8277）
> **npm 状态**: `next` 已指向此版本；`latest` 停在 0.2.2-rc.1（rc.3 时切至 rc.3）
> **性质**: **大重构车**——桌面 Host cookie 431 根因修复 + capability-seams 8 面重排 + 包结构 6 增 5 删 + 错误分类学进门
> **统计**: 4645 files changed, +160,844 / −58,399（vs rc.1）

---

## 关键事实

| 面 | rc.1 → rc.2 状态 |
|---|---|
| 兼容性闸门（`plugin-compatibility.ts` / `compatibility-preflight.ts`） | **零 diff**（engines.dsh 时代延续） |
| `docs/capability-seams.md` | **+48 行**——8 处语义重排，见下 |
| `docs/slot-catalog.md` | **零 diff** |
| `docs/persistence-catalog.md` | **+345 行**——`team/mode` 事件进门；union 加 `"refusal"`/`"retry"`；child 元数据 `label` 变可选；新对象 `{ enabled }` |
| `SESSION_FORMAT_VERSION` | 保持 4 |
| `docs/upgrade-guide/` 新增 | **47 篇 guide.md**（分 7 版：a.1=1 / rc.2=6 / rc.3=6 / rc.4=1 / a.2=9 / a.3=5 / **rc.1=19** 为最大批，rc.1 时点指南集中补挂） |
| 包结构 | **+6 新包 / −5 删包**（详见下节） |
| `apps/desktop/src/` | **web-document.ts +20 / main.ts +208**——431 修复落地 |
| `packages/deliverables/` | tool-present src 14 行改动（错误分类学）；ui-deliverables tests 20 行 |
| `vendor/cordis` | loader/include/schemastery 版本 bump 至 rc.2 号 |

---

## 桌面 Host Cookie 431 根因修复（重点）

**问题定位**：Chromium cookie **忽略端口**（cookies ignore ports）。早期版本 Host 用随机端口启动，每次 `authenticateWebHost()` 落一条 `dsh-auth-*` 到 `session.defaultSession.cookies`；`welcome-backend` 通过 `.get({url}).map(...).join('; ')` **把 jar 里同 host 全部 cookie 拼进请求头**——只增不减。累积到 ~72 条 × 平均 200B ≈ 16 KiB，撞 Node 默认 `maxHeaderSize`，Host HTTP 请求返 431，Web 认证失败。

**修法（釜底抽薪，两条并行）**：

1. **`removeLegacyHostCookies(cookies, url)`**（新增，`apps/desktop/src/web-document.ts:53-70`）——每次 Host 启动后 `void removeLegacyHostCookies(session.defaultSession.cookies, ready.url)`（`main.ts:551`，fire-and-forget），清 jar 里所有 `dsh-auth-*` 前缀。
2. **welcome 通道改**：`connectDesktopWelcome(url, cookie)` 新签名——**直接用刚 authenticate 那一份**，不再走 `.get().map().join()`；jar 从请求头构造路径上被完全绕过。

**官方 README 明说**（`apps/desktop/README.md:40`）：
> each Host start removes `dsh-auth-*` cookies that earlier releases left in the default session, because cookies ignore ports and would otherwise accompany every request to `127.0.0.1`.

**未做的事**（仍待插件层缓解）：
- **未抬 `server.maxHeaderSize`**——`git grep maxHeaderSize\|max-http-header-size\|HTTP_MAX_HEADER` 全仓零命中；非 `dsh-auth-*` 前缀的 cookie（Platform 视图/用户浏览留下的）仍会累积，只是 Host 认证通道不再受影响
- **未做 cookie 数量/字节水位守护**——rc.2 是断掉累加通道，不是设上限

## Capability-seams 8 面重排

| 变更 | 前 | 后 | 类型 |
|---|---|---|---|
| Office 服务扩语义 | `ctx.officeToPdf`（core） | **`ctx.officeKit`**（core）——增加 rendering+recalculation；包 `office-to-pdf`→`office-kit`；消费者新加 `tool-office` | 改名+扩面 |
| MCP 管理进门 | — | **`ctx.mcpManager`（core）** 新缝；包 `packages/mcp/mcp-manager`；reconcile mcp-client 实例、聚合连接状态、服务重启与探针 | 新缝 |
| DeepSeek Account 降级 | `ctx.deepseekAccount`（seam）——有 `deepseek-account-platform` provider + `api-account-controller` client | `ctx.deepseekAccount`（**service**）；两包都删 | seam→service 简化 |
| Terminals 加 provider | `ctx.terminals` 消费者 `tool-terminal` | 加 **`terminal-panel`** provider（`packages/experimental/terminal-panel`） | 新 provider |
| Sandbox 消费者加 | `ctx.sandbox` 消费者 `bash-sandbox`、`terminal-bash` | 加 **`api-terminal-controller`** | 消费者扩 |
| SandboxPolicy 消费者加 | `ctx.sandboxPolicy` 消费者 3 家 | 加 **`terminal-panel`** | 消费者扩 |
| **Agent-team 迁家** | `packages/experimental/agent-team` / `packages/experimental/tool-agent-team`（含 `agent-team-profile`）；语义="implicit-root roster + direct peer inbox delivery + shared task DAG + continuable-child lifecycle" | `packages/team/agent-team` / `packages/team/tool-agent-team`；`agent-team-profile` 删；**语义收缩为"shared task DAG for a subagent tree"**（peer inbox/continuable-child 都被砍） | 迁移+面收缩 |
| Web 提供方下架 | `ctx.web` provider 5 家（含 `web-search-exa` / `web-search-perplexity`） | provider 3 家（去 exa/perplexity） | 提供方删除 |

## 包结构增减

**新增 6**：
- `client/ui-account-notifications` — 账号通知 UI 半边
- `document/tool-office` — Office 工具（配 `ctx.officeKit` 消费面）
- `experimental/terminal-panel` — 终端面板（配 `ctx.terminals` / `ctx.sandboxPolicy`）
- `mcp/mcp-manager` — MCP 服务舰队管理
- `util/error` — 通用错误工具（供 `ToolArgsError` 等基座）
- `util/ripgrep` — ripgrep 集成

**删除 5**：
- `api/account-controller`
- `credentials/deepseek-account-platform`
- `experimental/agent-team-profile`
- `web/web-search-exa`
- `web/web-search-perplexity`

**迁移**：`packages/experimental/agent-team` → `packages/team/agent-team`；`packages/experimental/tool-agent-team` → `packages/team/tool-agent-team`。

## Deliverables 族变更

**tool-present 错误分类学**：所有 `new Error(...)` 换成语义化错误类，来自 `@deepseek-ai/dsh-tools`：

| 场景 | 旧 | 新 |
|---|---|---|
| `exec.agent === undefined` | `new Error('present requires an agent Session')` | `new ToolContextUnavailableError(...)` |
| 无 open turn | `new Error('present requires an open turn')` | `new ToolContextUnavailableError(...)` |
| 文件数越界 | `new Error('present accepts 1 to N files')` | `new ToolArgsError([...])` |
| 空 path | `new Error('present requires a non-empty file path')` | `new ToolArgsError([...])` |
| 非普通文件（lstat/stat 两处） | `new Error('not a regular file')` | `new FsError(..., 'FS_NOT_REGULAR_FILE')` |

**语义影响**：错误响应从"文本消息"升级为"分类 + 可选 code"，客户端可按 `code` 走条件处理；`FS_NOT_REGULAR_FILE` 是新 code。事件 schema、`PresentedFile` 类型、`deliverables/presented` 事件结构**均不变**。

**ui-deliverables**：仅 test 与 package.json bump，逻辑零改动。

## 对插件作者的即时含义

1. **桌面 Host cookie 431 自愈**：`runtimeGuard` 的抬 `maxHeaderSize` 对 **Host 认证通道**不再必要；若只解 431，升级 rc.2+ 即可，不必装插件。插件的 `retireAbove/keep` 仍对**非 Host 通道**（Platform/第三方站点 cookie）有效。
2. **装载判据未变**：闸门零 diff → 精确 `engines.dsh` 枚举无 `0.2.2-rc.2` 项者**继续拒载**。
3. **agent-team 面消费方需迁移**：若插件 import `packages/experimental/agent-team` 或 `experimental-tool-agent-team` 路径，需改到 `packages/team/*`；且**peer inbox / continuable-child 语义被砍**——若依赖这两点需自行重构或改用 subagent。
4. **office-to-pdf 消费方改名**：`ctx.officeToPdf` → `ctx.officeKit`；能力面扩展到 rendering+recalculation；插件 import 处需同步。
5. **Web 提供方下架**：若配置 `web-search-exa` / `web-search-perplexity`，rc.2 起会 mount 失败——需回落到 `web-search-deepseek` 或自建 provider。
6. **deepseek-account 类型变化**：seam → service，`deepseek-account-platform` 与 `api-account-controller` 已删；账号面消费方需查具体 import。
7. **mcp-manager / terminal-panel / account-notifications / util-error / util-ripgrep** 五新包全部进门；如需消费需显式加入 peer/devDeps 并升 rc.2 号。

## 未核实项

1. `packages/team/*` 迁移是否有兼容 shim（未 grep）；旧路径是否仍能装载待实测。
2. `packages/util/ripgrep` 是否已被内置工具消费（未在 capability-seams 出现 svc_ 节点）。
3. Persistence catalog 345 行的完整事件类型清单（仅扫过 sha256 锚变化点，未逐节列）。
4. 47 篇指南的迁移细节逐篇精读——留给按需引用。

## 复核命令

```bash
git -c http.proxy=http://127.0.0.1:30987 -c https.proxy=http://127.0.0.1:30987 \
  fetch https://github.com:443/deepseek-ai/deepseek-harness.git tag dsh-v0.2.2-rc.2 --no-tags --depth=1

git diff --shortstat dsh-v0.2.2-rc.1 dsh-v0.2.2-rc.2                                    # 4645 / +160844 / -58399
git diff --stat dsh-v0.2.2-rc.1 dsh-v0.2.2-rc.2 -- docs/capability-seams.md             # +48
git diff --stat dsh-v0.2.2-rc.1 dsh-v0.2.2-rc.2 -- docs/persistence-catalog.md          # +345
git diff --stat dsh-v0.2.2-rc.1 dsh-v0.2.2-rc.2 -- apps/desktop/src/                    # 桌面重点
git diff --name-status dsh-v0.2.2-rc.1 dsh-v0.2.2-rc.2 | grep -E "^[AD]\s+packages/[^/]+/[^/]+/package.json$"
git show dsh-v0.2.2-rc.2:apps/desktop/src/web-document.ts | grep -n "removeLegacyHostCookies\|dsh-auth-"
git grep -l "maxHeaderSize\|max-http-header-size" dsh-v0.2.2-rc.2                       # 应空
```
