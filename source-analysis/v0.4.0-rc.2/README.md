# DSH 0.4.0-rc.2 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.4.0-rc.2`（commit `29eacede0b60be1d4943f53ab40854d55a207ffd`）；npm 发布时间 `2026-12-29T11:51:58.925Z`（= 2026-12-29 19:51:58 +08）
> **npm 状态（2026-12-30 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.4.0-rc.2**、`next` = **0.4.0-rc.2**、`alpha` = **0.4.1-alpha.1`——0.4.0 线升为 `latest`/`next`
> **性质**: **0.4.0 线 rc.1 → rc.2 维护车（587 files / +2868 / −742）**。**受监视 16 面只有 `guides` 真变（+1 篇，335→336）**；`engines` 仅根 `package.json` blob 变、事实未变。其余 14 面全部零 diff。新指南 = **POSIX 新建文本文件默认 `0644`**（`write`/`apply_patch`/`ctx.fs.writeText`），是唯一作者面向动作。
> **口径说明**: 本地上游 clone 是浅克隆、经代理的 git fetch 拉不到本 tag；本卡数字来自 GitHub codeload 官方 tarball（rc.1 / rc.2）解包建成的快照仓 diff。逐文件内容可信；**commit 数与上游 commit 图不可考**。

---

## 关键事实

| 面 | rc.1 → 0.4.0-rc.2 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，第 **22** 个连续同 blob tag）；上界 `<0.5.0-0` 保持；枚举式 `engines.dsh` 补 `0.4.0-rc.2` 一行 |
| `SESSION_FORMAT_VERSION` | **保持 4**（`:93`，文件零 diff） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1`（根 `package.json` blob 变仅 version 行） |
| 根 `package.json` `version` | `0.4.0-rc.1` → **`0.4.0-rc.2`**（本车 diff 里 455 个 `package.json`，全部只改 version） |
| `docs/capability-seams.md` | **零 diff**（缝 **147**） |
| `slot-catalog.ts` | **零 diff**（槽 **161**） |
| `docs/persistence-catalog.md` | **零 diff**（66 event、SHA 全不变） |
| `docs/upgrade-guide/` | **+1 篇**（335→**336**）：`v0.4.0-rc.2/new-text-file-permissions/guide.md`（+ 中文 + i18n yaml） |
| `primitives` / `errors` / `settings` / `locale` / `plugin-manager-dom` / `skill-seam` / `tool-catalog` | **全零 diff**（primitives 224 / errors 54 / DOM 锚 578/629/861/866 / 工具包行 37） |
| 包结构 | **457 → 457（0 增 0 删）** |
| vendor | **零 diff**（仍 `4.3.0` 稳定线家族） |

---

## 核心变更

**唯一的作者动作：POSIX 上新建文本文件改 `0644`。**

- 官方指南：`docs/upgrade-guide/v0.4.0-rc.2/new-text-file-permissions/guide.md`。
- 变更：POSIX 上 `write`、`apply_patch`（`Add File`）、以及经 `ctx.fs.writeText` 创建文件的新文件，请求模式由 `0600` 改 **`0644`**；替换已有文件保留原 rwx 位。`umask 022` 时同机其他用户可读。
- 迁移：敏感文件改用 `umask 077`（或启动前设为 077），或放进 `mkdir -m 700 private` 的私有目录；SSH 用远端 helper 的 umask，桌面继承图形会话 umask。检查：写 `notes.txt` 后 `ls -l` 期望 `-rw-------`（umask 077）/ `-rw-r--r--`（umask 022）。
- 其余 587 文件里的大头是内部 UI/CSS（`ui-chat`/`ui-sidebar`/`ui-layout`…）、`packages/fs` + `util/file-operations` 的权限实现与测试、`.github/workflows` 与 `scripts/ci-results`、`benchmarks/transcript-restyle-browser`、`docs/core-guidelines` 等——**均未动 16 面受监视契约**（闸门/会话格式/缝/槽/持久化/primitives/errors/settings/locale/DOM 锚/工具目录/技能缝/包结构全零 diff）。

---

## 行为对照（rc.1 / 0.4.0-rc.2）

| 操作 | 0.4.0-rc.1 | 0.4.0-rc.2 |
|---|---|---|
| `write` 新建文本文件（POSIX，umask 022） | `0600`（仅属主） | **`0644`（同机可读）** |
| `apply_patch` Add File / `ctx.fs.writeText` 新文件 | `0600` | **`0644`** |
| 替换已有文件 | 保留原模式位 | 保留原模式位 |
| 所有缝/槽/event/工具/primitives/settings | — | **完全一致**（14 面零 diff） |

---

## 数据面速查

- **缝 147 / 槽 161 / event 66 / primitives 224 / errors 54 / 工具 37 / 指南 336（+1）/ 包 457（0/0）**——除指南外全部与 rc.1 相同。
- **闸门 blob `2e4ca5736a77` 第 22 连续**；`SESSION_FORMAT_VERSION` 4；`engines.node` 不变。
- **npm（2026-12-30 实测）**：`latest`=0.4.0-rc.2、`next`=0.4.0-rc.2、`alpha`=0.4.1-alpha.1。

---

## 未核实项（PENDING，不编数）

- 真机/端到端未实测；`0644` 行为未在 POSIX 实跑（仅指南文本 + fs 源码 diff 佐证）。
- 本地无上游完整 git 历史：本车内部 commit 数不可考；diffstat 取自官方 tarball 快照仓。

---

## 复核命令

```bash
# 快照仓（tarball 构建）路径：<外置根>/_tmp-dsh-041/repo
R=dsh-v0.4.0-rc.1; T=dsh-v0.4.0-rc.2
git -C $repo diff --shortstat $R $T                             # 587 files / +2868 / -742
git -C $repo diff --name-status $R $T -- docs/upgrade-guide     # A v0.4.0-rc.2/new-text-file-permissions/guide*.{md,i18n.yaml}
git -C $repo show $T:docs/upgrade-guide/v0.4.0-rc.2/new-text-file-permissions/guide.md | head -30   # mode 0644
git -C $repo rev-parse $T:packages/boot/app-boot/src/plugin-compatibility.ts   # 2e4ca5736a77…（第 22 连续）
git -C $repo show $T:docs/capability-seams.md | grep -cE '^\| .ctx'            # 147
git -C $repo show $T:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -c "^    key: '"   # 161
git -C $repo ls-tree -r --name-only $T -- docs/upgrade-guide | grep -c '/guide\.md$'   # 336
git -C $repo ls-tree -r --name-only $T -- packages | grep -c '/package\.json$'         # 457
git -C $repo diff --shortstat $R $T -- vendor/                 # 空（vendor 零 diff）
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json   # 2026-12-30：latest=next=0.4.0-rc.2 / alpha=0.4.1-alpha.1
```

---

## 时间线

- `2026-12-29 19:51:58 +08` — npm 发布 `0.4.0-rc.2`（commit `29eacede0b`）
- `2026-12-30` — 本页建档（基线 `dsh-v0.4.0-rc.1`）；同日实测 npm：`latest`=`next`=0.4.0-rc.2、`alpha`=0.4.1-alpha.1
