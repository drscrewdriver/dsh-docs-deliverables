# DSH 0.4.0-rc.1 断代变更

> **数据源**: `deepseek-ai/deepseek-harness` tag `dsh-v0.4.0-rc.1`（`a27af8b2726eccfcbdbffc1c79b5100248bb81bc`，2026-12-26 23:42:48 +08，tag commit 标题 `Merge pull request #11261 from deepseek-harness/update_welcome_version`）
> **npm 状态（2026-12-27 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.5**、`alpha` = **0.4.0-alpha.3**、`next` = **0.4.0-rc.1**——**0.4.0 线首个 RC 走 `next` 通道，`alpha` 仍停在 0.4.0-alpha.3**
> **性质**: **0.4.0 线首个 rc / 收口车（alpha.3 → rc.1）——零动作车**。477 files / +494 / −486：其中 **473 个 `package.json` 只改 `version` 串**（`0.4.0-alpha.3` → `0.4.0-rc.1`），其余 **4 个文件**是欢迎语去掉硬编码的「0.2 版本」措辞（`ui-settings-models` 的 8 语 `welcomeBody` + 对应测试/期望）。**全部 16 个监视图的契约事实零变化**：闸门 blob、会话格式、错误码、能力缝、槽、持久化、设置核心、DOM 锚、locale、primitives、engines.node、包结构、升级指南、工具目录、skill 缝均无 diff。唯一值得记的是 **vendor 18 包从 `*-alpha.4` 转正到稳定版**（如 cordis `4.2.2-alpha.4` → `4.3.0`），但 **`vendor/**/src` 零文件改动**。
> **统计**: `git diff --shortstat alpha.3 rc.1` = 477 files / +494 / −486；`git diff --stat alpha.3 rc.1 -- vendor/` = 18 files / 18 insertions / 18 deletions（全是 `package.json` 的 `version` 行）。

---

## 关键事实

| 面 | alpha.3 → 0.4.0-rc.1 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，第 **21** 个连续同 blob tag）；上界保持 `<0.5.0-0`；枚举式 `engines.dsh` 补 `0.4.0-rc.1` 一行 |
| `SESSION_FORMAT_VERSION` | **保持 4**（`:93`，文件零 diff） |
| 根 `engines.node` | **值不变** `^24.22.3 \|\| >=26.13.1` |
| 根 `package.json` `version` | `0.4.0-alpha.3` → **`0.4.0-rc.1`**（另有 472 个子包/应用 `package.json` 只改 `version`） |
| `docs/capability-seams.md` | **零 diff**（缝 **147**） |
| `slot-catalog.ts` | **零 diff**（槽 **161**） |
| `docs/persistence-catalog.md` | **零 diff**（66 event、SHA 全不变） |
| `primitives` / `errors` / `settings` / `locale` / `plugin-manager-dom` / `skill-seam` | **全零 diff** |
| `docs/tool-catalog.md` | **零 diff**（工具包行 37） |
| `docs/upgrade-guide/` | **零 diff**（335 篇，+0 / −0） |
| 包结构 | **457 → 457（0 增 0 删）**；sync 窄口径 448 不变 |
| vendor | **版本族转正**：`4.2.2-alpha.4` → **`4.3.0`**（cordis）、cosmokit `1.10.2-alpha.4`→`1.11.0`、schemastery `3.20.2-alpha.4`→`3.21.0`、timer `1.3.2-alpha.4`→`1.4.0`、http `1.6.3-alpha.4`→`1.7.0`、loader/include/group/hmr/logger-console `1.2.2-alpha.4`→`1.3.0`、element `0.3.3-alpha.4`→`0.4.0`、fetch-file `1.0.6-alpha.4`→`1.1.0`、im 六包 `4.0.3/5.0.3-alpha.4`→`4.1.0/5.1.0`。**18 个 `package.json` 各只改 `version`，`vendor/**/src` 零 diff**——是发稳定版串，不是把 alpha.4 源码重构带进来 |
| 其余 4 个非 `package.json` 文件 | `packages/client/ui-settings-models/src/client/locales.ts`（8 语 `welcomeBody` 去掉「0.2 版本」字样）、`apps/web/tests/scaffold.ts`、`apps/web/tests/expected/onboarding-deepseek-config/welcome.expected.md`、`packages/client/ui-settings-models/tests/welcome-notice.client.spec.tsx`（测试改为断言 8 语均**不含硬编码 `0.2`**）——纯文案/测试，无插件契约变化 |

---

## 核心变更

**没有需要插件作者动手的变更。** 本车可归纳为两件事：

1. **版本号发版**：根与 472 个子包/应用的 `package.json` `version` 从 `0.4.0-alpha.3` 抬到 `0.4.0-rc.1`（473 个清单文件）。
2. **欢迎语去版本号硬编码**：`ui-settings-models` 的 `WELCOME_NOTICE_COPY` 8 个 locale 的 `welcomeBody` 去掉「0.2 版本」前缀；`welcome-notice` 测试从断言「en/zh 精确文案」扩为「8 语精确文案且都不含 `0.2`」；对应 web 期望快照/scaffold 同步。终端用户可见的只是欢迎弹窗文案变为不带版本号的「处于预览阶段」。
3. **vendor 转正（仅版本串）**：18 个 vendored 包全部从 `*-alpha.4` 发到稳定线（cordis `4.3.0` 等）。**源码 0 行改动**，不引入 alpha.2 之后的新行为；对插件作者的 `inject`/服务键/类型无新增动作（`std:timer`、`ctx.std`、`ctx.config` 缝表移除等仍是 alpha.2/alpha.3 已登记的事实）。

---

## 行为对照（alpha.3 / 0.4.0-rc.1）

| 操作 | 0.4.0-alpha.3 | 0.4.0-rc.1 |
|---|---|---|
| 所有 `ctx.*` 缝、槽、事件、工具、primitives、settings | — | **完全一致**（16 个受监视面零事实 diff） |
| 欢迎弹窗文案 | 含「0.2 版本」 | **不含版本号**（8 语） |
| `vendor/cordis` 版本串 | `4.2.2-alpha.4` | **`4.3.0`**（源码同 alpha.4） |
| `engines.dsh` 枚举清单 | 到 `0.4.0-alpha.3` | 补 `0.4.0-rc.1` 一行 |

---

## 数据面速查

- **缝 147 / 槽 161 / event 66 / 工具包行 37 / 指南 335 / 包 457（窄口径 448）**——全部与 alpha.3 相同。
- **primitives / errors / settings / locale / DOM 锚 `578/629/861/866` / skill 缝** 全零 diff。
- **vendor**：`*-alpha.4` → 稳定版（18 包仅 `package.json`）。
- **npm（2026-12-27 实测）**：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、**`next`=0.4.0-rc.1**。

---

## 未核实项（PENDING，不编数）

- 真机/端到端未实测；本车无官方指南，结论完全来自 tag 间 diff 与计数（477 files 中 473 个 package.json + 4 个文案/测试文件，逐文件已过）。
- 浅克隆逐 tag：alpha.3↔rc.1 tag 间 diff 可用，**本车内部 commit 数不可考**；tag 只指向 `update_welcome_version` 的 merge commit，不据此推断发版 PR 列表。

---

## 复核命令

```bash
R=dsh-v0.4.0-alpha.3; T=dsh-v0.4.0-rc.1
git -C $repo rev-parse $T                                      # a27af8b2726eccfcbdbffc1c79b5100248bb81bc
git -C $repo diff --shortstat $R $T                            # 477 files / +494 / -486
git -C $repo diff --name-only $R $T | grep -v '/package\.json$'  # 仅 4 个文案/测试文件
git -C $repo diff --shortstat $R $T -- vendor/                 # 18 files / +18 / -18（仅 package.json）
git -C $repo show $T:packages/boot/app-boot/src/plugin-compatibility.ts | sha256sum   # 2e4ca5736a77…（第 21 个连续）
git -C $repo show $T:docs/capability-seams.md | grep -cE '^\| .ctx'   # 147
git -C $repo show $T:packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -c "^    key: '"   # 161
git -C $repo ls-tree -r --name-only $T -- docs/upgrade-guide | grep -c '/guide\.md$'   # 335
git -C $repo ls-tree -r --name-only $T -- packages | grep -c '/package\.json$'         # 457
git -C $repo show $T:vendor/cordis/package.json | grep -m1 '"version"'                 # 4.3.0
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json       # 2026-12-27：latest=0.3.0-rc.5 / alpha=0.4.0-alpha.3 / next=0.4.0-rc.1
```

---

## 时间线

- `2026-12-26 23:42:48 +08` — `dsh-v0.4.0-rc.1` tag（`a27af8b272`）
- `2026-12-27` — 本页建档（0.4.0 线首个 RC；基线 `dsh-v0.4.0-alpha.3`）
- `2026-12-27` — npm 实测：`latest`=0.3.0-rc.5、`alpha`=0.4.0-alpha.3、`next`=0.4.0-rc.1
