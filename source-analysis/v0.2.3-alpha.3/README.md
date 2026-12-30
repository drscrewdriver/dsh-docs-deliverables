# DSH 0.2.3-alpha.3 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.3-alpha.3`（`841f76d3c5`，2026-11-28 19:40 +08）
> **npm 状态**: 发布 2026-11-28T12:35Z，**发布当时为 `alpha` 标所指**（接掌 alpha.2；2026-12-05 起由 alpha.4 接掌）；`latest`/`next` 未动（仍 0.2.2-rc.5，稳定通道在 0.2.2 线尾）
> **性质**: **0.2.3 线首个功能大车**（对比 alpha.1 重组车 / alpha.2 近空 bump 车）——客户端运行时切 **React 19**、三个 Client 包转 **`immediately` 动态插件包**（导入面从包根迁 `/client` 子路径）、General Settings 行迁入 **group item 槽**、新增 `INVALID_TOOL_ARGUMENTS` 错误码、一大批 `experimental/*` 能力包（environment/im/read-aloud/tts/sidechat/connectors）落地
> **统计**: 6033 files changed, +249458 / −32204（vs alpha.2）——排除 package.json 后 **5582 实质文件**，**非 bump 车**

---

## 关键事实

| 面 | alpha.2 → alpha.3 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（装载判据未换挡，延续 `2e4ca5736a77` 系） |
| `docs/capability-seams.md` | **+8 缝 / 0 删**（`connectors`、`environments`、`im`、`piAiProviders`、`readAloud`、`sharedTexture`、`textToSpeech`、`tools.execute`） |
| `slot-catalog.ts` | **+12 槽 / 0 删**（全加性，见核心变更 §2） |
| `packages/llm/llm/src/error.ts` | **+1 码 / 0 删**（新增 `INVALID_TOOL_ARGUMENTS`，见核心变更 §3） |
| `docs/persistence-catalog.md` | blob 变化，event 名集合未变（仅 SHA 重算，解析 JSONL 者留意） |
| `SESSION_FORMAT_VERSION` | **保持 4**（types.ts blob 变，值不变） |
| 根 `engines.node` | **保持 `^24.22.3 \|\| >=26.13.1`**（package.json blob 变，值不变） |
| `settings` / `locale` / `cordis-root` / `skill-seam` | **零 diff 面** |
| 包结构 `packages/**/package.json` | **406 → 428**（+25 / −3），见核心变更 §4 |
| React 版本（ui-primitives devDeps） | **`^18.2.0` → `^19.3.1`**（react + react-dom 同升），见核心变更 §1 |
| Client 包导入面 | `ui-primitives` / `ui-slots` / `ui-dockkit` 转 `immediately` 动态插件包，**推荐 specifier 改 `<package>/client`**，见核心变更 §1 |
| 插件详情页 DOM 锚 | `data-plugin-config` 行号漂移（见「锚点刷新」段） |
| `docs/upgrade-guide/` | **guide.md 201 → 231 主题**（+30，全文件 603 → 693（三语），全挂 `v0.2.3-alpha.2/` 目录，见核心变更 §5） |

---

## 核心变更

### 1. 🔴 客户端运行时换代：React 19 + 三包转动态插件包（导入面根 → `/client`）

两条官方指南同源，构成本车**对 client 插件作者最大的断裂面**：

- **`react-19-client-runtime`**：Web/Desktop shell 的共享模块表把 React 由 **18.3 换成 19.3**，DSH 包按 `@types/react` 19.3 编译，**不再支持 React 18**。客户端插件从共享模块表 `import` react/react-dom 即跑 React 19。**自带打包的 React 18 副本创建的元素在 19 下不渲染**。React 19 删除的 API 运行期抛错，插件最易踩：`ReactDOM.render`、`findDOMNode`、`unmountComponentAtNode`、`react-dom/test-utils`、字符串 ref、legacy context、函数组件上的 `defaultProps`/`propTypes`。类型面：全局 `JSX` 命名空间消失、`useRef` 必须传参、callback ref 不得返回非清理值、`FC` 返回 `ReactNode | Promise<ReactNode>`（`SlotComponent` 已接受该返回类型）。**ref 现为普通 prop**：读 `element.props.ref`，读 `element.ref` 会告警。
- **`client-packages-dynamic-plugins`**：`@deepseek-ai/dsh-client-ui-primitives`、`-ui-slots`、`-ui-dockkit` 三包由静态链接（包根=浏览器 ESM，带 `__$dsh_client_module_manifest`）改为 **`immediately: true` 动态插件包**（同 `ui-renderer`）。包根 `src/index.ts` 删除，换成 stub `src/index.js`（**仅 `export function apply(){}`**，是 immediately Client 行的空 Host 入口）；真实导出迁至 `src/client/index.ts` → `lib/client.js`；`types` 从 `lib/types/index.d.ts` → `lib/types/client/index.d.ts`；新增 `exports["./client"]`、`./assets/*`、`./locale/*.json`；新增 `dsh.client{platform:"web",inject:[],immediately:true}` 块。**推荐 specifier = `<package>/client`**（值、类型、`declare module` 增强都用它）。DSH 保留两条兼容承诺（测试钉住）：**TS 侧**仍可从包根 import 类型并 `declare module '<package>'` 增强（root types 与 `/client` types 是同一份声明文件，两种拼写可混写）；`@deepseek-ai/dsh-client-store` 不变、仍静态链接。`/client` 值导出「暂时保留、后续将逐步收缩」。

> ⚠ 断裂本质：从**包根 import 值**（组件/hook）会拿到空 Host 入口 → **tsc 可能仍过、运行期组件缺失**（与 VD-022-023-09「包导出面清理」同族）。落卡 **VD-022-023-16**（导入面）+ **VD-022-023-17**（React 19）。

### 2. 🔴 槽目录 +12（全加性，无删除）

`packages/extensions/cordis-client-runner/src/client/slot-catalog.ts` 本车新增 12 个 slot key，**0 移除**——旧槽注入不受影响：

| 新槽族 | key |
|---|---|
| General Settings 分组（本车内置行迁入目标，见 §5 `general-settings-group-slots`） | `settings.general.group`、`settings.general.group.data.item`、`.display.item`、`.interaction.item`、`.notifications.item`、`.updates.item` |
| Connectors | `connectors.actions`、`connectors.custom` |
| Office 文档侧栏 | `sidebar.right.tab.document.office.native`、`.native.action`、`.spreadsheet` |
| Sidechat | `sidechat.conversation` |

内置 General Settings 行**从 `settings.general.item` 迁入 group item 槽**：第三方若用「旧 `settings.general.item` + 内置行 ID」shadow 某内置行，**升级后不再遮蔽该行**，反而在默认 Preferences 组多出一条独立行（加性 `settings.general.item` 仍支持；语言/外观/字体偏好仍留原槽；setting key 与持久化值不变）。落卡 **VD-022-023-18**。

### 3. 🔴 新错误码 `INVALID_TOOL_ARGUMENTS`

`packages/llm/llm/src/error.ts` 本车 **+1 码、0 删**。pi-ai 路由返回「completed arguments 非法 JSON 或非对象」的工具调用时，LLM error finish 与该轮 `turn/end` error 报 **`INVALID_TOOL_ARGUMENTS`**（原 `MALFORMED_RESPONSE`）。默认 normal 重试策略已把它列入 `retryableCodes` → 该请求会被重发而非结束轮次。迁移：分类 error finish / `turn/end` 处补该码；自定义 `retryPolicy` 若显式设 `retryableCodes` 且想重试则手动加入；用 `ctx.llm.providerRetryPolicy(<provider>)` 校验。落卡 **VD-022-023-19**（与 VD-021-022-02 `CONTENT_REFUSED`、VD-022-023-14 错误模型体系化同族）。

### 4. 🟡 包结构 406 → 428（+25 / −3）

**重命名/迁址**（`import` 宿主内部包路径者受影响，但按禁则本不应 import 内部包）：
- `packages/core/tool-executor-native` → **`tool-registry-native`**（指南 `tool-registry-roots`）
- `packages/core/tool-executor-ptc` → **`tool-registry-ptc`**
- `packages/document/tool-office` → **`packages/document/tool-document`**（指南 `office-tools-renamed-document`）

**新增包**（多为本车 §能力缝 +8 的落地载体，集中在 `experimental/`）：
`client/ui-responsive`、`core/tool-registry-{native,ptc}`、`document/tool-document`、`shared-texture/shared-texture`，及 `experimental/` 一批：`client-ui-connectors`、`client-ui-office-frame-forwarding`、`client-ui-read-aloud`、`client-ui-sidechat`、`environment`、`environment-local`、`environment-ssh`、`environment-ssh-config`、`frame-forwarding`、`im`、`im-bundle`、`im-session-commands`、`llm-mock`、`office-frame-forwarding-bundle`、`read-aloud`、`read-aloud-bundle`、`sandbox-policy-git`、`speech-to-text-deepseek`、`text-to-speech`、`text-to-speech-deepseek`。

### 5. 🟡 官方升级指南 +30 主题（全挂 `v0.2.3-alpha.2/` 目录）

新增 30 个 guide 主题目录（guide.md **201 → 231** 篇，含中英等三语则总文件 603 → 693）。**注意落地版本 ≠ 指南目录名**（同 §6 纪律：目录名 = 变更所属版本，本车 alpha.3 才落地）。与插件契约强相关的 8 篇：

| 指南主题 | 对应断裂/能力面 | 本库落卡 |
|---|---|---|
| `react-19-client-runtime` | React 18→19 | VD-022-023-17 |
| `client-packages-dynamic-plugins` | 包根→`/client`、`immediately` | VD-022-023-16 |
| `general-settings-group-slots` | settings group item 槽 shadow 断裂 | VD-022-023-18 |
| `invalid-tool-arguments-code` | `INVALID_TOOL_ARGUMENTS` | VD-022-023-19 |
| `hoc-slot-children-outlet` / `slot-class-name-props` | 槽 HOC/props 约定 | 锚点刷新（slot-catalog 行号） |
| `office-tools-renamed-document` / `tool-registry-roots` | 包改名迁址 | §4 layout |
| `theme-standard-prop` / `responsive-standard-props` | 客户端 props 约定 | dsh-plugin-dev §3 |

其余为宿主工程/实验能力（`forge-*`、`cua-*`、`windows-cua-identities`、`desktop-channel-convergence`、`headless-session-preset`、`voice-input-cloud-default`、`time-context-reminder`、`conversation-focus-kinds`、`session-panel-indicators`、`sdk-cordis-inspect`、`cordis-inspect-providers-host-runner`、`factory-content-roots`、`list-item-roots`、`bundle-row-package-selection`、`workspace-changes-timeout`、`sqlite-event-rows`、`client-packages-dynamic-plugins`、`apply-patch-default-on`、`forge-viewer-list-rows` 等），非插件契约面，镜像同步时批量归档。

### 6. 🟡 槽内空占位不再是「真空」：`:empty` 判空从此静默失效（2026-12-16 补）

本车改了 `ui-renderer` 的 **list 空分支**：alpha.1/alpha.2 是

```js
if (list.length === 0) return <>{opts?.fallback ?? null}</>
```

本车起改为 `return outlet(opts?.fallback, moduleName)`，并让工厂外壳落 `data-slot-factory`（`ANCHOR_STYLE = display:contents`）。

**后果**：任何「空槽」在 DOM 里不再为空——槽根内恒有 `display:contents` 的 `span[data-slot]` / `span[data-slot-factory]` 子元素。因此

- `span[class*="_panelTrailing"]:empty`、`:not(:has(*))` 之类**空判据在 alpha.3+ 永远不命中**（alpha.1/alpha.2 命中），且无任何报错；
- 以 `:empty` 给空槽补「零宽」样式的插件（典型：侧栏行尾内容槽的居中补偿）会**整体空转**，居中差出 15.5px（31px 保留位的一半）而无人察觉。

实测：`list.length === 0) return outlet(` 在 alpha.1/alpha.2 命中 0，alpha.3/alpha.4/0.3.0-alpha.1/rc.1/rc.2 均为 1。

**处方**：不要用 `:empty` / `:not(:has(*))` 判空；在目标行/槽上**无条件**写清零规则（如 `min-width:0`），把「有没有 occupant」交给内容自己决定。落卡 `VD-022-023-31`（与 alpha.1 篇 §6 成对）。`data-slot*` 锚点属于渲染器实现细节，**不要**把修复建立在它们上面。

---

## 对插件作者的即时含义

1. **必做（有 client UI 的插件）**：把从 `dsh-client-ui-{primitives,slots,dockkit}` **包根** import 的值/类型/`declare module` 全部改写 `<package>/client`（VD-022-023-16）。
2. **必做（React 插件）**：核对不再依赖 React 18 专属 API（`ReactDOM.render`/`findDOMNode`/字符串 ref/函数组件 `defaultProps`），按 React 19 迁移（VD-022-023-17）。
3. **必做（shadow 内置 General 行的插件）**：把目标槽从 `settings.general.item` 改到对应 `settings.general.group.*.item`，同步 `PropsRuntime` 泛型（VD-022-023-18）。
4. **应做（按错误码分类/重试的插件）**：error finish / `turn/end` 分类补 `INVALID_TOOL_ARGUMENTS`；自定义 `retryableCodes` 酌情加该码（VD-022-023-19）。
5. **装载判据**：枚举式 `engines.dsh` 清单需追加 `0.2.3-alpha.3` 行（本车换 runtime 字符串，caret 免动）。
6. **零动作者**：纯 host 半、无 client UI、不 shadow 内置行、不按 LLM 错误码分支的插件——本车契约面（闸门/locale/cordis-root/skill-seam/SESSION_FORMAT/engines.node）无破坏。
7. **应查（给侧栏行/槽写样式的插件）**：`:empty` 判空在本车起不命中；alpha.1 起行内 trailing 槽的 `margin-left:auto` 与 31px 保留位会让 `justify-content` 失效。改无条件清零 + 按 `_panelEntryWide` 收口（详见 `VD-022-023-31`，数据层 alpha.1 篇 §6）。

---

## 未核实项

1. **本车未做装机冒烟**：React 19 与 `/client` 迁移的**运行态**表现（尤其 `declare module '<pkg>'` 从包根增强的兼容承诺是否在所有 bundler 下兑现）仅源码+指南级 VERIFIED，未 farm。落卡标 VERIFIED（源码级），运行态待冒烟。
2. **14 键探针串**：沿续 alpha.1/2 口径未校准，本车未复跑（记 PENDING）。
3. `persistence-catalog.md` 的 event **SHA 具体变化**未逐条展开（名集合已确认不变）；解析 JSONL 按 event SHA 分支的工具需自行重算。
4. `experimental/*` 新包（environment/im/tts 等）是否暴露稳定插件契约缝，本轮只登记 §能力缝 +8 名单，未逐缝读实现。

---

## 复核命令

```bash
git -C <harness> --no-pager diff --shortstat dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3          # 6033 / +249458 / -32204
git -C <harness> --no-pager diff --numstat dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3 | grep -vc 'package.json$'  # 5582 实质文件

# §1 React 19 + 包根→/client
git -C <harness> --no-pager diff dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3 -- packages/client/ui-primitives/package.json  # types→lib/types/client, 新增 ./client + dsh.client, react ^18→^19
git -C <harness> show dsh-v0.2.3-alpha.3:packages/client/ui-primitives/src/index.js         # 仅 export function apply(){}
git -C <harness> ls-tree --name-only dsh-v0.2.3-alpha.3 packages/client/ui-primitives/src/  # 只剩 client/ 与 index.js

# §2 槽 +12
git -C <harness> --no-pager diff dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3 -- packages/extensions/cordis-client-runner/src/client/slot-catalog.ts | grep -E '^\+.*key:'

# §3 错误码
git -C <harness> --no-pager diff dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3 -- packages/llm/llm/src/error.ts | grep INVALID_TOOL_ARGUMENTS

# §4 包增删
git -C <harness> --no-pager diff dsh-v0.2.3-alpha.2 dsh-v0.2.3-alpha.3 --name-status -M -- 'packages/**/package.json' | grep -E '^(A|R|D)'

# §5 指南 +30
git -C <harness> ls-tree -r --name-only dsh-v0.2.3-alpha.3 -- docs/upgrade-guide | grep -c '/guide\.md$'   # 231（a.2 为 201）
git -C <harness> show dsh-v0.2.3-alpha.3:docs/upgrade-guide/v0.2.3-alpha.2/react-19-client-runtime/guide.md | head -20
git -C <harness> show dsh-v0.2.3-alpha.3:docs/upgrade-guide/v0.2.3-alpha.2/client-packages-dynamic-plugins/guide.md | head -20

npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json   # alpha=0.2.3-alpha.3；latest=next=0.2.2-rc.5
```

---

## 时间线定位

- 0.2.3 线：[`alpha.1`](../v0.2.3-alpha.1/README.md)（跨线重组车，声明 Node 地板）→ [`alpha.2`](../v0.2.3-alpha.2/README.md)（运行时统一车，近空 bump）→ **`alpha.3`（本车，0.2.3 线首个功能大车）**。
- 与前两线开局节奏一致：**大线首段先重组/bump，真正的能力断裂在第三车集中释放**（0.2.1 线是 alpha.3 编排+客户端符号换代，0.2.2 线是 alpha.3 功能段，0.2.3 线是 alpha.3 React19+客户端包换代）。**跨线闸门 blob 仍保持零 diff**——断裂集中在「客户端运行时与导入面」，不在「装载判据」。
- alpha.3 → 下一车观察点：`/client`「暂时保留、后续收缩」的值导出何时真正削减；`experimental/*` 能力（environment/im/tts/connectors）是否从实验区毕业进稳定缝。
