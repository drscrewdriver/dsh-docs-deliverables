# DSH 0.2.2-rc.3 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.2-rc.3`（`38a6a5c965`，2026-11-13 13:26 +08，PR #8397）
> **npm 状态**: `next` = 0.2.2-rc.3；`latest` 仍在 0.2.2-rc.1（rc.3 未推 latest；**2026-11-19 复核：`latest` 已由 rc.1 上提至 rc.5**）；`alpha` 停 0.2.2-alpha.3
> **性质**: **小补丁车**——一个新实验服务进门；桌面/deliverables/闸门 全部零 diff
> **统计**: 515 files changed, +10,988 / −669（vs rc.2）

---

## 关键事实

| 面 | rc.2 → rc.3 状态 |
|---|---|
| 兼容性闸门（`plugin-compatibility.ts` / `compatibility-preflight.ts`） | **零 diff** |
| `docs/capability-seams.md` | **+4 行**——`ctx.deepseekChatImport` 新缝进门（service 类，experimental 包，无 provider/client 消费者） |
| `docs/slot-catalog.md` | **零 diff** |
| `docs/persistence-catalog.md` | **零 diff** |
| `docs/subsystems/persistence.md` / `.zh.md` | **+19 行/份**——cordis-catalog 生成段新增 `ctx.deepseekChatImport` API 卡 |
| `SESSION_FORMAT_VERSION` | 保持 4 |
| `docs/upgrade-guide/` 新增 | **零**——本车没写作者面向指南 |
| 包结构 | **+1 新包**：`packages/experimental/deepseek-chat-import` |
| `apps/desktop/src/` | **零 diff**（cookie 431 修复实际在 rc.2，此前误标 rc.3） |
| `packages/deliverables/` / `ui-deliverables/` | **零 diff**（仅 4 个 package.json 版本号 bump） |
| `vendor/cordis` | **零 diff** |

---

## 新增：`ctx.deepseekChatImport`（实验）

**职责**：把 DeepSeek 网页版聊天导出（zip）逐会话导入为本机 Session；owner-only 上传路由 + 大小上限探针。

**接口**（生成段引自 `docs/subsystems/persistence.md`，源在 `packages/experimental/deepseek-chat-import/src/index.ts`）：

```ts
interface DeepseekChatImportService {
  /**
   * Report the limits the browser checks before uploading. Only the owner may
   * import, so every other principal is refused.
   * @throws {RemoteError} `deepseekChatImport/owner-only` for a caller that is not the owner.
   */
  @Remote limits(signal: AbortSignal): DeepseekChatImportLimits
}
```

**capability-seams 表新增行**（`docs/capability-seams.md`）：
> `ctx.deepseekChatImport` | `service` | `deepseek-chat-import` | - | - | - | Serves the owner-only upload route that imports each conversation of a DeepSeek chat export as a Session, and the upload limits the browser checks first.

**类型**：`service`（非 seam、非 core）；**无 provider 也无 client 消费者**——单包自闭合，只在路由/Remote 端点面暴露。

**权限模型**：owner-only。非 owner 直接抛 `RemoteError` code = `deepseekChatImport/owner-only`。

## 对插件作者的即时含义

1. **零跟进入选**：本车没有 author-facing 破坏；`engines.dsh` 枚举无 `0.2.2-rc.3` 项的插件在 rc.3 宿主上仍**精确匹配失败**（同 rc.2 装载判据不变）。
2. **实验面消费谨慎**：`deepseek-chat-import` 是 experimental 包，接口带 `@Remote`，但无 client-side 消费者——插件若要用其路由需自行组 `ctx.deepseekChatImport`，且需评估 Experimental 面的稳定性预期。
3. **`dsh-auth-*` 前缀**：如果自有插件（如 cookie 清理/守护类）用前缀名，避开 `dsh-auth-` 前缀，否则 rc.2 起会被桌面启动时 `removeLegacyHostCookies()` 一并清掉。

## 未核实项

1. `deepseek-chat-import` 包的具体路由路径与 upload 上限默认值（`git show dsh-v0.2.2-rc.3:packages/experimental/deepseek-chat-import/src/index.ts` 待读全）。
2. 该实验包是否被 desktop / web bundle 默认挂载（未 grep bundle cordis.patch.yml）。
3. rc.3 未切 `latest` 是短期修复车策略还是等待期——需持续观察 npm dist-tag。

## 复核命令

```bash
git -c http.proxy=http://127.0.0.1:30987 -c https.proxy=http://127.0.0.1:30987 \
  fetch https://github.com:443/deepseek-ai/deepseek-harness.git tag dsh-v0.2.2-rc.3 --no-tags --depth=1

git diff --shortstat dsh-v0.2.2-rc.2 dsh-v0.2.2-rc.3                                    # 515 / +10988 / -669
git diff --stat dsh-v0.2.2-rc.2 dsh-v0.2.2-rc.3 -- docs/capability-seams.md             # +4
git diff --stat dsh-v0.2.2-rc.2 dsh-v0.2.2-rc.3 -- docs/subsystems/persistence.md       # +19
git diff --stat dsh-v0.2.2-rc.2 dsh-v0.2.2-rc.3 -- apps/desktop/src/                    # 空
git diff --stat dsh-v0.2.2-rc.2 dsh-v0.2.2-rc.3 -- packages/deliverables/ packages/client/ui-deliverables/  # 只 package.json bump
git diff --name-status dsh-v0.2.2-rc.2 dsh-v0.2.2-rc.3 | grep "^A.*package\.json$"      # 只 deepseek-chat-import

npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json        # next=0.2.2-rc.3, latest=0.2.2-rc.1
```

## 与 rc.2 的关系（时间线纠正）

上一版误记：早期分析把「桌面 Host cookie 431 修复」归到 rc.3——**实际在 rc.2**（`dsh-v0.2.2-rc.2` tag 已含 `removeLegacyHostCookies()` 与 welcome 通道改造）。本车 rc.3 只是版本 bump + `deepseekChatImport` 一个实验服务。见 [`v0.2.2-rc.2/README.md`](../v0.2.2-rc.2/README.md) §桌面 Host Cookie 431 根因修复。
