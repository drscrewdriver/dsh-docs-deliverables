# DSH 0.2.3-alpha.2 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.3-alpha.2`（`4b399c39a6d1`，2026-11-22 16:50 +08，PR #8961）
> **npm 状态**: 发布 2026-11-22T09:57Z，**现 `alpha` 标所指**（同日接掌 alpha.1）；`latest`/`next` 未动（仍 0.2.2-rc.5，稳定通道在 0.2.2 线尾）
> **性质**: **工程/文档收尾车**——packages 实质仅 3 文件且全为注释措辞跟进，零行为变化；官方 Node 迁移指南落地；master merge 收口
> **统计**: 488 files changed, +806 / −707（vs alpha.1）——其中 413 个 package.json 版本行，实质 **75 文件**

---

## 关键事实

| 面 | alpha.1 → alpha.2 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，第 8 个连续同 blob tag） |
| `docs/capability-seams.md` | **零 diff**（blob `34eb7e70c70a`，与 alpha.1 同） |
| `docs/persistence-catalog.md` | **零 diff**（blob `331cf9e566f0`，与 alpha.1 同） |
| `SESSION_FORMAT_VERSION` | 保持 4 |
| `packages/llm/llm/src/error.ts` | 零 diff（无新错误码） |
| 根 `engines.node` | 保持 `^24.22.3 \|\| >=26.13.1` |
| `vendor/` / `pnpm-lock.yaml` | 换 blob（`20bce3a8c5df`→`774164ab6d00`） |
| 包结构 | **0 增 / 0 删 / 0 改名**（alpha.1 的 47 处重组后收口） |
| `packages/` 实质文件 | **仅 3 个，全为 v8-ignore 注释措辞跟进**（见核心变更 §1） |
| `docs/upgrade-guide/` | **200 → 201 篇**：+`v0.2.3-alpha.1/node-24-22-3/`（三语，**挂 alpha.1 目录但本车才落地**） |
| CI / 工程面 | `.github/workflows/` 20+ 文件小改、desktop `verified-versions.json`、上游 `.agents/notes` 批量（工程自有，非契约面） |

**探针**：14 键计数串未复跑（同 alpha.1 车口径未校准问题，见该 README 未核实项 #1）。

---

## 核心变更：Node 口径统一 + 迁移指南落地（零代码行为）

### 1. packages 实质 3 文件：注释口径统一

三处 diff 全是 v8-ignore 注释措辞，**无逻辑变化**：

- `packages/boot/app-boot/src/profile-resolution/resolver.ts`
- `packages/boot/hmr/src/package-manifest.ts`
- `packages/ptc-runtime/ptc-runtime-node/src/imports/vm-modules.ts`

统一前："CI coverage runs Node 24 v2; the Node 24.0 matrix exercises the v1 adapter" → 统一后："**supported Node releases use v2; the v1 adapter serves Node before 24.12, below the supported floor**"——把测试矩阵口径改为「受支持地板」口径，与 alpha.1 的 `engines.node` 抬升对齐。

### 2. 官方指南：`v0.2.3-alpha.1/node-24-22-3/` 落地

- 内容：DSH 要求 Node.js **24.22.3+（24.x 线）或 26.13.1+**（`engines.node` = `^24.22.3 || >=26.13.1`）；动因 = 首批捆绑 2026-11 undici 安全修复的版本；影响 npm 安装 / 源码检出 / Python SDK `DSH_RUNTIME_MODE=node` 开发载体；打包桌面与 SDK 捆绑运行时自带 24.22.3 不受影响。
- **挂 `v0.2.3-alpha.1/` 目录但本车（alpha.2）才出现**——变更在 alpha.1、指南在 alpha.2 落地，又一例「指南落地晚于变更」（同 rc.5 搜索指南挂 `v0.2.2-rc.4` 目录的先例，官方目录命名惯例 = **变更所属版本**，非落地版本）。

### 3. 工程面：CI 批量小改 + master 收口

- `.github/workflows/` 20+ 文件（`ci.yml` +9/−6、`desktop-publish`/`desktop-rollout` 各 5 行等）——工程自有面，非插件契约。
- desktop `tests/updates/electron-updater/verified-versions.json` +2/−2（更新器白名单跟进）。
- 上游仓 `.agents/notes/` 12 组文档小改（其内部治理，不进本库分析面）。
- **master tip 推进至本 tag commit**（`4b399c39a6`）——0.2.3 线内容全部收口进主干，无在研分叉。

---

## 行为对照（默认组合、无已存选择）

| 面 | alpha.1 | alpha.2 |
|---|---|---|
| 全部运行行为 | — | **零变化**（packages 3 文件仅注释） |
| 官方文档 | 145+54 补挂篇 | +`node-24-22-3` 迁移指南（Node 钉版跟进步骤） |
| npm `alpha` | 占 6 小时 | **接掌（现值）** |

---

## 对插件作者的即时含义

1. **零必做**：契约面（闸门/seams/persistence/error/slot/engines.node）与 alpha.1 完全同 blob，行为零变化。
2. **装载判据**：枚举式 `engines.dsh` 清单需加 `0.2.3-alpha.2` 行（或已含 `0.2.3-alpha.1` 的枚举串需追加）；caret 免动。
3. **Node 钉版部署**：若 alpha.1 时还没升 Node，本车的官方指南给出迁移三步（升 Node → `node --version` 验证 → `pnpm install` + 启动冒烟）。
4. **`alpha` 通道消费方**：按 `alpha` 标装的部署现在装到 alpha.2——与 alpha.1 无行为差异，可无脑跟。

---

## 未核实项

1. CI workflow 批量小改的具体意图未逐文件读（工程自有面，不影响插件契约）。
2. `verified-versions.json` 的 ±2 行内容未展开（desktop 更新器白名单，与插件面无关）。
3. alpha.1 车遗留的 14 键探针串校准、54 篇补挂指南逐篇主题，本轮仍未做（见 alpha.1 README 未核实项）。

---

## 复核命令

```bash
git fetch https://github.com/deepseek-ai/deepseek-harness.git tag dsh-v0.2.3-alpha.2 --no-tags --depth=1

git diff --shortstat dsh-v0.2.3-alpha.1 dsh-v0.2.3-alpha.2                               # 488 / +806 / -707
git diff --numstat dsh-v0.2.3-alpha.1 dsh-v0.2.3-alpha.2 | grep -vc 'package\.json$'     # 75 实质文件
git rev-parse dsh-v0.2.3-alpha.1 dsh-v0.2.3-alpha.2:packages/boot/app-boot/src/plugin-compatibility.ts  # 同 blob 2e4ca5736a77
git diff dsh-v0.2.3-alpha.1 dsh-v0.2.3-alpha.2 -- packages/boot/app-boot/src/profile-resolution/resolver.ts packages/boot/hmr/src/package-manifest.ts packages/ptc-runtime/ptc-runtime-node/src/imports/vm-modules.ts  # 仅注释
git show dsh-v0.2.3-alpha.2:docs/upgrade-guide/v0.2.3-alpha.1/node-24-22-3/guide.md | head -20  # Node 24.22.3/26.13.1 指南
git ls-tree -r --name-only dsh-v0.2.3-alpha.2 -- docs/upgrade-guide | grep -c 'guide\.md$'  # 201（a.1 为 200）
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json         # alpha=0.2.3-alpha.2；latest=next=0.2.2-rc.5
```

---

## 时间线定位

- 0.2.3 线：[`alpha.1`](../v0.2.3-alpha.1/README.md)（2026-11-22 00:45 +08，跨线重组车）→ **`alpha.2`（同日 16:50 +08，本车，收尾；现 `alpha`）**。
- 同日双车 + master tip 收口到本 tag：0.2.3 线以「大重组车 + 小收尾车」开局，**主干与版本线齐平**——下一轮观察重点回到「master 是否再分叉」。
- 与 0.2.2 线开局对照：0.2.2 也以「alpha.2 大段（7242 files）+ alpha.3 功能段」开局——大线首车挂主干积累是两线一致的节奏，跨线闸门 blob 均保持。
