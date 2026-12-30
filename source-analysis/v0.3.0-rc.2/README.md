# DSH 0.3.0-rc.2 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.3.0-rc.2`（`3c8592f5417a5cb74e52832ac656260f3a3b58ee`，2026-12-14 15:17:45 +08，PR #10504）
> **npm 状态（2026-12-17 实测，钉 `--registry=https://registry.npmjs.org`）**: `latest` = **0.3.0-rc.2**、`next` = **0.3.0-rc.2**、`alpha` = `0.3.0-alpha.1`——**稳定通道本车起换到 0.3.0 预发布线**；rc 车以前「latest 仍是 0.2.2-rc.5」的结论作废
> **性质**: 0.3.0 线第三个 tag、**CUA 转内置设置车**——把 Computer use 从「可选实验 bundle」收成 Web/Desktop 的内置插件设置（`ui-cua.enabled`，默认 false），`@deepseek-ai/dsh-cua-bundle` 整包退役并由宿主在 profile 加载时自动迁移；CUA 包群从 `packages/experimental/` 整体迁到 `packages/computer-use/`（`frame-forwarding` → `shared-texture/`）；UI 面补一个 keyed 槽 `plugins.item.control`。**装载判据、会话格式、Node 地板、工具目录、primitives 导出面、类型面、持久化事实全部零 diff**。
> **统计**: 浅克隆 `deepseek-harness` 里 `git rev-list --count dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.2` = **1**（squash merge，提交标题 `fix(cua-windows): release held system mouse on toggleMouse up`）；tag 间 `git diff --stat` = **4112 files changed, +19767 / −56664**——其中 **1885 个是 `.agents/notes` 内部笔记**，其余主要为文档去行号、包迁址与 CUA 相关改动。**不要用文件数判「这车很大」**。

---

## 关键事实

| 面 | rc.1 → 0.3.0-rc.2 状态 |
|---|---|
| 兼容性闸门 `packages/boot/app-boot/src/plugin-compatibility.ts` | **零 diff**（blob 仍 `2e4ca5736a775aceadb0a2a10140af61f94ed2ac`，第 **14** 个连续同 blob tag） |
| `SESSION_FORMAT_VERSION` | **保持 4**（`packages/core/session/src/types.ts:92`）；`SessionOrigin` 仍三变体（文件零 diff） |
| 根 `engines.node` | **保持 `^24.22.3 \|\| >=26.13.1`**（`package.json` 只改 `version` 行） |
| `docs/capability-seams.md` | **缝数仍 138**（零增删）；diff 仅 4 行源码路径：`packages/experimental/cua*` → `packages/computer-use/cua*`、`experimental/frame-forwarding` → `packages/shared-texture/frame-forwarding` |
| `packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` | **key +1 / −0**（150 → **151**）：`plugins.item.control`（keyed/root，已占 key `ui-cua`）；**occupant 变化两处**：`plugins.item` +`cua ComputerUseSettings id 'ui-cua'`；`plugins.bundle.activation` 与 `plugins.bundle.config` 各删 `cua … key '@deepseek-ai/dsh-cua-bundle'`（两槽 `keyDomain` 同步去掉该 key） |
| 包结构 `packages/**/package.json` | **净 −1**（本文档口径 = `packages/**/package.json` 全量计数 453 → **452**；旧台账的 445→444 是更窄的统计范围，**两种口径不能相加或互证**）：7 个**重命名**（`experimental/{app-cast,cua,cua-animations,cua-macos,cua-mcp,cua-windows}` → `computer-use/` 同名；`experimental/frame-forwarding` → `shared-texture/frame-forwarding`）+ 1 个**删除**（`experimental/cua-bundle`）；`packages/experimental/` 子目录 89 → **81**。**包名全部不变** |
| `docs/upgrade-guide/` 主题 | **278 → 280**（+2）：`v0.3.0-rc.1/cua-bundle-retired/`（**目录名 = 变更所属版本，落地在本车**）、`v0.3.0-rc.2/cua-native-cleanup/`；另新增用户向 `docs/user/guide/computer-use{,-mcp}.md` 与 6 张截图 |
| `docs/persistence-catalog.md` | blob 变、**事实零变化**：event 名集合与 SHA 表全同（560 行 diff 全是 `Sources:` 把 `file:line` 收成 `file`） |
| `docs/config-catalog.md` | blob 变、**事实零变化**（全 catalog 的 `source` 链接统一去行号）；删 `@deepseek-ai/dsh-cua-bundle` 条目；cua 源路径改 `packages/computer-use/cua/src/index.ts` |
| `docs/tool-catalog.md` | **零 diff** |
| `packages/client/ui-primitives/src/client/index.ts` | **零 diff**（blob `3972af8732bce0d95217d5bbb41c299323d0073d`，导出名集合不变） |
| `packages/llm/llm/src/error.ts` | **零 diff**（错误码集合不变） |
| `packages/settings/settings/src/index.ts`、`packages/skill/skill/src/index.ts` | **均零 diff** |
| `vendor/cordis/src/context.ts` | **零 diff**（`5cbb27d6c6ed`）；`vendor/cordis/package.json` 仍 `4.2.0` |
| `vendor/im/adapter-lark/src/**` | **有实质源码改动**（9 文件 / +358 / −30）：`card.ts`、`card-markdown.ts`、`post.ts` 改写 + `shared.ts` 增 ~89 行「强调符/标点边界」判定，goldens 与 spec 同步更新 |
| 插件详情页 DOM 锚 `data-plugin-config` | 行号 **708 / 758 / 894 / 900 → 711 / 761 / 897 / 903**；CSS `PluginManagerPage.module.css` **零 diff**，`.detailSections` 仍 `display:flex; flex-direction:column`（`:1604`） |
| 插件管理器分档清单 `packages/util/official-bundles/src/plugin-manager.ts` | `EXTENSION_BUNDLES` −`cua-bundle` +`experimental-auto-review`；`MORE_BUNDLES` −auto-review；`EXPERIMENTAL_BUNDLES` −`cua-bundle` −`cua-mcp`；`HIDDEN_BUNDLES` 成员未变（仅顺序） |

---

## 核心变更

### 1. 🔴 Computer use 收进内置插件设置：`@deepseek-ai/dsh-cua-bundle` 整包退役

官方指南 `v0.3.0-rc.1/cua-bundle-retired/`（**挂 rc.1 目录、落地在 rc.2**）。

| 面 | 旧（0.3.0-rc.1） | 新（0.3.0-rc.2） |
|---|---|---|
| bundle | `@deepseek-ai/dsh-cua-bundle`（`packages/experimental/cua-bundle`，含 `cua.patch.yml`）——「macOS/Windows 可选实验 bundle」 | **整包删除**；Computer use 由 **Web/Desktop 组合内置的 `ui-cua` 行**提供 |
| 开关 | 靠「选中 bundle」隐式开启 | `@deepseek-ai/dsh-cua` Config +**`enabled: Volatile<boolean>`，默认 `false`**（`packages/computer-use/cua/src/index.ts:602` 接口 / `:615` schema）；apply 里 `ctx.reflect.provide('cuaEnabled', true, () => config.enabled.get())` 与 `onChange('enabled')`（`:631` / `:632`），下游 native 行 `inject: [cuaEnabled]` |
| 用户入口 | Plugins 列表里的一张 bundle 卡 | **Plugins → Built-in plugin settings → Computer use** |
| 退役 patch 的替代 | `@deepseek-ai/dsh-cua-bundle/cua.patch.yml` | **`@deepseek-ai/dsh-web-app/cua.patch.yml`**（`packages/bundle/web-app/cua.patch.yml`）+ 该行 `config.enabled: true` |
| profile 迁移 | — | 宿主在 profile 加载时跑 **`packages/boot/app-boot/src/migrate-cua.ts`**（新增） |

迁移器行为（源码级，逐条）：

1. 触发条件：`dsh.profile.bundles` 含退役包，**或** `dependencies` 有该键。
2. 若被选中：读 `cordis.patch.yml`（不存在则 `[]`），**仅当** profile 未挂 `@deepseek-ai/dsh-web-app` **且** 没有 `id: cua-runtime` 行时，把 web 的 `cua.patch.yml` 行插入到最前。
3. 找到 `id: ui-cua`（且 `name` 缺省或为 `@deepseek-ai/dsh-cua`）且带 `config` 的行 → 缺 `enabled` 则置 `true`；找不到这类行 → 追加 `{ id: 'ui-cua', name: '@deepseek-ai/dsh-cua', config: { enabled: true } }`。
4. 从 `dsh.profile.bundles` 与 `dependencies` 移除退役包；**若只是 `dependencies` 残留（未被选中）→ 只删依赖、不打开开关**。

> ⚠ 因此「升级后 CUA 没开」是**设计行为**（原本没选中的不会被打开）；发布说明必须写「到内置设置里打开关」，并说明**已有应用授权保留**。

### 2. 🟡 CUA 包群迁址：`experimental/` → `computer-use/`，`frame-forwarding` → `shared-texture/`

| 旧路径 | 新路径 | git 状态 |
|---|---|---|
| `packages/experimental/cua` | `packages/computer-use/cua` | R093 |
| `packages/experimental/cua-macos` | `packages/computer-use/cua-macos` | R095 |
| `packages/experimental/cua-windows` | `packages/computer-use/cua-windows` | R097 |
| `packages/experimental/cua-mcp` | `packages/computer-use/cua-mcp` | R097 |
| `packages/experimental/cua-animations` | `packages/computer-use/cua-animations` | R089 |
| `packages/experimental/app-cast` | `packages/computer-use/app-cast` | R095 |
| `packages/experimental/frame-forwarding` | `packages/shared-texture/frame-forwarding` | R089 |
| `packages/experimental/cua-bundle` | （删除） | D |

**包名一个都没变**（`@deepseek-ai/dsh-cua`、`@deepseek-ai/dsh-frame-forwarding` … 仍可用）——断的只是**路径级引用**（`file:` / `link:` / `import '…/src/…'` / tsconfig paths / vitest alias / CI 的 `grep packages/experimental`）。`packages/computer-use/computer-use` 本就在该目录，未动。

### 3. 🟡 槽 +1：`plugins.item.control`

- `key: 'plugins.item.control'`，kind **`keyed`**、scope **`root`**、`replaceRisk: 'shadows-shipped-ui'`，声明处 `packages/client/ui-plugin-manager/src/client/slot-contract.ts:168`。
- 语义：「**内置项卡片与详情页头共享的一个可选控件**」，按该项的注册 id 派发 key；card 与 detail header **共用一个 entry**。
- 已占 key：**`ui-cua`**（`cua ComputerUseControl`）。
- 同车 occupant 变化：`plugins.item`（`:166`）新增 `cua ComputerUseSettings id 'ui-cua'`；`plugins.bundle.activation`（`:156`）与 `plugins.bundle.config`（`:174`）各删除 `cua PermissionSetup / PermissionPanel key '@deepseek-ai/dsh-cua-bundle'`，两槽 `keyDomain` 的「already taken」清单同步去掉该 key。

### 4. 🟡 插件详情页 DOM 锚再漂（第三次）

`PluginManagerPage.tsx` 的 `data-plugin-config`：696/745/863/869（≤alpha.4）→ 708/758/894/900（alpha.4 ～ rc.1）→ **711/761/897/903（rc.2）**。CSS `PluginManagerPage.module.css` 本车**零 diff**，`.detailSections` 的 `display:flex; flex-direction:column; gap:32px; margin-top:32px` 仍在 **`:1604`**（旧文写 `:1528` 是更早实测值，已过期）。`order` 压卡片手法原样成立。

### 5. ⚪ vendor/im（Lark 适配器）源码改动

9 文件 / +358 / −30，全在 `vendor/im/adapter-lark`：`modes/card.ts`、`modes/card-markdown.ts`、`modes/post.ts` 改写，`modes/shared.ts` 新增约 89 行「强调符（`*` / `**` / `~~`）与标点边界」判定（`EmphasisEdges` / `emphasisDelimiter` / CommonMark 0.29–0.31 标点分类），goldens 与 `*.spec.ts` 同步。**`vendor/cordis` 源码与版本号均未动。**

### 6. ⚪ 官方 bundle 分档表变化（插件管理器展示面）

`packages/util/official-bundles/src/plugin-manager.ts`：`EXTENSION_BUNDLES` 去掉 `@deepseek-ai/dsh-cua-bundle`、把 `@deepseek-ai/dsh-experimental-auto-review` 从 `MORE_BUNDLES` 升进来；`EXPERIMENTAL_BUNDLES` 去掉 `cua-bundle` 与 `cua-mcp`；`HIDDEN_BUNDLES` 成员未变（`cua-mcp` 仍在隐藏集，仅顺序变动）。这是**宿主内部清单**，不是公开契约。

---

## 对插件生态的影响（三档）

| 档 | 命中条件 | 动作 |
|---|---|---|
| 🔴 **必须改** | ①代码/模板/profile 里写 `@deepseek-ai/dsh-cua-bundle`（含 import 它的 `cua.patch.yml`）；②自建组合原先靠该 bundle 带起 native 行 | ①删导入，补丁改引 `@deepseek-ai/dsh-web-app/cua.patch.yml`；②自挂 `ui-cua` 行（`config: { enabled: true }`）+ 平台 native 行，或直接挂 `dsh-computer-use` + provider；发布说明补「到内置设置打开关」 |
| 🟡 **建议核** | ①profile/CI 引宿主内部路径 `packages/experimental/cua*`；②在 `plugins.bundle.activation` / `plugins.bundle.config` 上注册 `key: '@deepseek-ai/dsh-cua-bundle'`；③测试/文档写死 `data-plugin-config` 行号 | ①改 `packages/computer-use/cua*` / `packages/shared-texture/frame-forwarding`（**或直接按包名**）；②改挂 `plugins.item.control` 或自定义 key；③改属性选择器，别留行号 |
| ⚪ **零动作** | 只走公开 `ctx.*` 缝、公开 slot、按包名 import 的插件 | 无需改；声明面仅补枚举式 `engines.dsh` 的 `0.3.0-rc.2` 一行（`latest`/`next` 都指它） |

---

## 未核实项（PENDING，不编数）

1. **14 键探针串**本轮**未复跑**（该口径命令至今未归档）——本表只列 blob/文件级可复核事实。
2. **装机运行时**验证（在 rc.2 宿主上实装一个依赖 `ui-cua` 的插件、观察 `cuaEnabled` 注入）**未做**——只有源码级与官方指南证据。
3. **`make clean` 残留场景**（指南 `cua-native-cleanup` 的复现）**未在本机复现**：本仓工作树落后 origin 且未构建 `packages/experimental/*` 原生产物。
4. `apps/desktop`（26 文件）与 `apps/web`（49 文件）的本车改动**未逐文件读**，只按「面」判定为对内改动；若后续发现桌面端 CUA 入口变化，应回补本节。

---

## 复核命令（逐条可跑）

```bash
cd <ws>/deepseek-harness

# 车体规模
git rev-list --count dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.2          # 1（squash）
git diff --stat dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 | tail -1      # 4112 files, +19767/−56664
git diff --name-only dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 | awk -F/ '{print $1"/"$2}' | sort | uniq -c | sort -rn | head

# 零动作面（应全为「同 blob」）
for f in packages/boot/app-boot/src/plugin-compatibility.ts \
         packages/client/ui-primitives/src/client/index.ts \
         packages/llm/llm/src/error.ts \
         vendor/cordis/src/context.ts \
         packages/settings/settings/src/index.ts \
         packages/skill/skill/src/index.ts ; do
  a=$(git rev-parse dsh-v0.3.0-rc.1:$f); b=$(git rev-parse dsh-v0.3.0-rc.2:$f)
  [ "$a" = "$b" ] && echo "SAME $f ${a:0:12}" || echo "DIFF $f ${a:0:12} -> ${b:0:12}"
done
git diff --stat dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 -- docs/tool-catalog.md   # 空
git show dsh-v0.3.0-rc.2:packages/core/session/src/types.ts | grep -n 'SESSION_FORMAT_VERSION ='   # 4
git show dsh-v0.3.0-rc.2:package.json | grep -A2 '"engines"'                                    # ^24.22.3 || >=26.13.1

# 缝表：数量不变、只有路径改写
for t in dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2; do
  echo -n "$t "; git show $t:docs/capability-seams.md | grep -cE '^\| `ctx\.[A-Za-z]+`'
done                                                                       # 138 / 138
git diff dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 -- docs/capability-seams.md | grep -E '^[-+]' | grep -vE '^[-+][-+]'

# 槽：+1 与 occupant 变化
git diff dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 -- \
  packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | \
  grep -E "^[-+].*(key: |'cua |keyDomain|source:)"
git show dsh-v0.3.0-rc.2:packages/client/ui-plugin-manager/src/client/slot-contract.ts | grep -n 'plugins.item'   # :166 / :168

# CUA 退役与迁移
git ls-tree -d --name-only dsh-v0.3.0-rc.2 packages/experimental/ | grep cua-bundle   # 空
git ls-tree -d --name-only dsh-v0.3.0-rc.2 packages/computer-use/                     # 7 个目录
git grep -l "dsh-cua-bundle" dsh-v0.3.0-rc.2 -- packages docs apps                   # 只剩迁移器/测试/指南
git show dsh-v0.3.0-rc.2:packages/boot/app-boot/src/migrate-cua.ts
git show dsh-v0.3.0-rc.2:packages/computer-use/cua/src/index.ts | grep -n 'enabled'  # :602 / :605 / :615 / :631 / :632

# 包迁址
git diff --name-status dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 -- 'packages/*/*/package.json'  # 7×R0xx + 1×D

# 详情页锚
git show dsh-v0.3.0-rc.2:packages/client/ui-plugin-manager/src/client/PluginManagerPage.tsx | grep -n data-plugin-config      # 711/761/897/903
git show dsh-v0.3.0-rc.2:packages/client/ui-plugin-manager/src/client/PluginManagerPage.module.css | grep -n '\.detailSections'  # 1604

# 持久化 / 配置目录：只有去行号
git diff dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 -- docs/persistence-catalog.md | grep -E '^[+-]' | grep -vE '^(\+\+\+|---)' | grep -vc 'Source'   # 0
git show dsh-v0.3.0-rc.2:docs/config-catalog.md | grep -c 'cua-bundle'   # 0

# 指南
git diff --name-status dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2 -- docs/upgrade-guide
for t in dsh-v0.3.0-rc.1 dsh-v0.3.0-rc.2; do
  echo -n "$t "; git ls-tree -r --name-only $t docs/upgrade-guide | grep -c '/guide\.md$'
done                                                                       # 278 / 280

# npm 通道（钉 registry）
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json
# 2026-12-17: { alpha: 0.3.0-alpha.1, latest: 0.3.0-rc.2, next: 0.3.0-rc.2 }
```

---

## 时间线定位

| 版本 | 主题 | 卡片 / 章节 |
|---|---|---|
| `0.3.0-alpha.1` | 执行宿主改名 + Session 状态层上移（跨 minor 开线） | `dsh-plugin-peer-adapt` VD-023-030-01~15；本文库 `source-analysis/v0.3.0-alpha.1`、`v0.3.0-migration.md` §十一 |
| `0.3.0-rc.1` | 线内收口：rewind 撤场 + 活动条目行尾席位 | VD-030-030-01~07；`source-analysis/v0.3.0-rc.1`、`v0.3.0-migration.md` §十八、`compatibility-guide.md` §三十一 |
| **`0.3.0-rc.2`** | **CUA 转内置设置：bundle 退役 + 包群迁址 + 槽 +1** | **VD-030-030-08~14；`source-analysis/v0.3.0-rc.2`（本文）、`v0.3.0-migration.md` §十九、`compatibility-guide.md` §三十二** |