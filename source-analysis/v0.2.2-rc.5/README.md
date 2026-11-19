# DSH 0.2.2-rc.5 断代变更

> **数据源**: `deepseek-ai/DeepSeek-Harness` tag `dsh-v0.2.2-rc.5`（`9c2670d3bce5`，2026-11-18 17:45 +08，PR #8728）
> **npm 状态**: `next` = 0.2.2-rc.5（发布 2026-11-18T13:17Z，**0.2.2 线现尾版**）；**`latest` 已于 2026-11-19T05:43Z 由 rc.1 上提至本版（现 `latest`=`next`=rc.5，0.2.2 线正式接掌稳定通道）**；`alpha` 停 0.2.2-alpha.3
> **性质**: **搜索默认值换代车**——base 组合不再钉 `searchProvider`，改为按模型路由自动选 provider；插件面零断裂
> **统计**: 433 files changed, +917 / −594（vs rc.4）——其中 **380 个 package.json 版本行**（+380/−380），实质 **53 文件 / +537 −214**

---

## 关键事实

| 面 | rc.4 → rc.5 状态 |
|---|---|
| 兼容性闸门 `plugin-compatibility.ts` | **零 diff**（blob `2e4ca5736a77`，0.2.2 全线同一 blob） |
| `docs/capability-seams.md` | **零 diff**（`810ff60c1509`）——`ctx.web` 缝语义变了但 seam 表零改 |
| `docs/persistence-catalog.md` / schema | **零 diff**（`33d9aa439563`） |
| `slot-catalog.ts` / `docs/subsystems/slots.md` | **零 diff**（`617b47fe2f29`） |
| `SESSION_FORMAT_VERSION` | 保持 4 |
| `vendor/` / `pnpm-lock.yaml` | **零 diff** |
| 包结构 | **0 增 / 0 删 / 0 改名** |
| `docs/upgrade-guide/` | **+1 篇**（144 → 145），目录 `v0.2.2-rc.4/web-search-deepseek-model-default/`（三语 + i18n 哈希） |
| `docs/subsystems/web.md` / `.zh.md` | **+13/−3 行/份**——新增 `llmProvider` 字段与按路由选择的规则段 |
| `docs/config-catalog.md` | +5/−2——`WebRuntimeConfig.searchProvider` 的 JSDoc 改写 |
| `apps/desktop/src/` · `packages/deliverables/` | **零 diff**（仅版本行） |

**探针**（同 rc.4 口径，rc.3 / rc.4 / rc.5 **逐列全等**）：
`installSettingsSection=0 · installSection=3 · settingsScope=0 · configForms=87 · prototype.volatile=1 · evaluatePluginCompatibility=11 · data-plugin-config=2 · settings.plugin.item=1 · plugins.row.config=14 · plugins.detail.section=9 · allow-version=9 · snapshotEvents=318 · engines.dsh=30 · locale/en.json=19`

---

## 核心变更：搜索 provider 改为按模型路由自动选

### 1. 组合层：base 不再钉搜索提供方

`packages/bundle/base/cordis.patch.yml:488-491`：

```yaml
- id: web
  name: '@deepseek-ai/dsh-web'
  config:
    fetchProvider: http      # 只剩 fetch 固定；searchProvider 行已删
```

此前该行是 `searchProvider: deepseek-search-api` + `fetchProvider: http`。删掉后 `searchProvider` 处于**未配置**态，由 `dsh-web` 在执行期按路由裁决。

### 2. 缝层：`dsh-web` 内建路由偏好（`packages/web/web/src/index.ts`）

```ts
const DEEPSEEK_MODEL_ROUTES = new Set(['deepseek-official', 'deepseek-account'])  // :58
const DEEPSEEK_ROUTE_SEARCH_PROVIDER = 'deepseek-official'                        // :64
const OTHER_ROUTE_SEARCH_PROVIDER   = 'deepseek-search-api'                       // :67
```

- `selectSearchProvider(llmProvider)`（:229-237）算出 `preferredId` 传入 `resolveProvider`；
- `resolveProvider`（:307-330）在**已配置 id 分支之后、唯一可用分支之前**插入一步：`usable.find(p => p.id === selection.preferredId)` 命中即返回（:318-319）；
- 兜底顺序不变：配置 id → **路由偏好** → 唯一可用 → `WEB_PROVIDER_AMBIGUOUS` / `WEB_PROVIDER_UNAVAILABLE`。

**注意**：偏好只在"该 provider 已注册且 `available()`"时生效。两个 DeepSeek 搜索 provider 都没注册时行为与旧版一致（单可用 → 用它；多可用 → 歧义）。

### 3. 请求契约：`WebSearchRequest` 新增可选 `llmProvider`

`packages/web/web/src/types.ts:46` 新增 `readonly llmProvider?: string`——"本次搜索所服务的模型请求的 provider 路由 id"；缺省 = 该搜索不服务任何模型请求。

`packages/web/tool-web/src/search.ts:409-410` 由工具侧填充：

```ts
const llmProvider = exec.agent?.session.requestContext()?.provider
const result = await runSearchQueries(ctx, queries, maxResults, llmProvider, exec.signal)
```

即取**发起调用的 Session 最近一次模型请求的路由**（`session.requestContext()` 在 rc.4 之前就已存在，非本车新增 API）。`searchReady(llmProvider)` 同步改为按同一路由选 provider（`index.ts:221`），保证"就绪判断"与"实际执行"指向同一 provider。

### 4. 设置页：新增「自动选择」语义与文案

- `providerLegacy` 文案 8 语全改：**`DeepSeek (legacy)` → `DeepSeek server-side search`** / **`DeepSeek（旧版）` → `DeepSeek 服务端搜索`**（zh/ja/es/fr/de/ru/pt 同步）。
- 新增 locale 键 `searchAutoHint`（`locales.ts:8`，8 语齐备）：未存选择时页面显示"跟随当前会话的模型：DeepSeek 模型使用 DeepSeek 服务端搜索，搜索不按次收费；其他模型使用 DeepSeek Search API。"
- `WebSearchCard.tsx:69,77-78`：`searchAuto = search.auto && search.selected === AUTO_ID` 时用 `searchAutoHint` 顶替 provider 描述，并挂搜索指南链接；**不渲染任何 provider 配置面板**。
- 菜单项从 `['DeepSeek Search API', 'DeepSeek（旧版）']` 变为 `['自动选择', 'DeepSeek Search API', 'DeepSeek 服务端搜索']`（AUTO 项本就存在，本车只是让它成为默认选中且带解释文案）。

### 5. Messages 搜索 provider：支持条目自带 snippet

`packages/web/web-search-deepseek/src/types.ts:16` 新增 `snippet?: string | null`；`provider.ts:178` 改为：

```ts
const snippet = item.snippet != null && item.snippet.length > 0 ? item.snippet : snippets.get(item.url)
```

即**优先用结果条目自带的摘要**，没有才回落到 URL 键控的 `cited_text` 引用。旧行为是"只用 citation 摘要"，导致 Anthropic 兼容端点返回无 `citations` 的 text 块时 sources 普遍无摘要。

---

## 行为对照（默认组合、无已存选择）

| 会话所在路由 | rc.4 及以前 | rc.5 |
|---|---|---|
| `deepseek-official` / `deepseek-account` | `deepseek-search-api`（Search API，按次计费） | **`deepseek-official`（Messages 搜索，无按次费用、按模型 token 计费）**，并追加 `web/deepseek-search-llm-request` 事件 |
| 其他模型路由 | `deepseek-search-api` | `deepseek-search-api`（不变） |
| 模型请求之外（无 `llmProvider`） | `deepseek-search-api` | `deepseek-search-api`（不变） |
| 已存 `searchProvider` 或 `DSH_WEB_SEARCH_PROVIDER` | 按配置 | 按配置（**偏好完全不生效**） |

**网关部署的坑（官方指南明写）**：Messages 搜索端点**不跟随模型 provider 的 base URL**——解析顺序为 `web-search-deepseek.baseURL` → `$DEEPSEEK_SEARCH_BASE_URL` → `https://api.deepseek.com/anthropic/v1`。DeepSeek 模型 provider 指向自建网关的部署，升级后搜索会把 key 发到官方端点并失败，直到改存 Messages Base URL 或改钉 Search API。

---

## 对插件作者的即时含义

1. **默认行为翻转、零编译错**：任何**没**钉 `searchProvider` 的部署（= 全部默认组合用户）在 DeepSeek 模型会话里，搜索从 Search API 切到 Messages 搜索。若插件对搜索结果做后处理，观察面变化有两处：①`sources[].snippet` 现在可能来自条目自带字段（更常见、更完整）；②Session 日志多出 `web/deepseek-search-llm-request` 事件（log-only，持久化 catalog 未变）。
2. **`WebSearchRequest` 加字段是加性变更**：自己实现 `WebSearchProvider` 的插件**无需**处理 `llmProvider`（除非想按路由分支）；自己调用 `ctx.web.search({ query, maxResults })` 的插件**不传** `llmProvider` 就等价于"不服务模型请求" → 在 rc.5 上仍走 `deepseek-search-api`，行为与 rc.4 相同。
3. **不要读 `searchProvider` 配置来判断"当前用的是哪个 provider"**：未配置时它可能是 `undefined` 而实际运行的是路由偏好 provider。要判断请走 `searchReady(llmProvider)` 或直接观察日志事件。
4. **设置页文案锚要改**：DOM/快照测试若断言 `DeepSeek（旧版）` 或菜单项数组，rc.5 起会失败（菜单变三项、旧版改名、AUTO 默认选中）。
5. **装载判据零变化**：闸门 blob 全线同一；枚举式 `engines.dsh` 清单必须单列 `0.2.2-rc.5` 行，caret `^0.2.2-alpha.1` 天然命中。
6. **与 rc.4 叠加**：rc.4 的 `CONTENT_REFUSED` 与 rc.5 的搜索默认**互不相关**，但都属"错误码/默认值级"静默变化——升级到 rc.5 等于同时吃到两车。

---

## 未核实项

1. `web/deepseek-search-llm-request` 事件在 Messages 搜索路径上的触发频率（每次搜索一次？多 query 扇出时几次？未读 `provider.ts` 全部写入点）。
2. 官方 `docs/capability-seams.md` 对 `ctx.web` 的描述**未改**（仍是旧的选择语义表述）——生成段与实际代码存在口径滞后，以 `packages/web/web/src/index.ts` JSDoc 为准。
3. `snapshots/session/web-search-*-endpoint-guidance/` 的改动属测试夹具重排（rc.5 起 Messages 搜索成为 DeepSeek 路由默认，夹具无需再显式钉 `deepseek-official`），未逐行核。
4. 发布节奏已闭环：rc.5 于发布次日（2026-11-19T05:43Z）切 `latest`——此前 rc.2/rc.3/rc.4 三车均未切（`latest` 停在 rc.1 达三车之久），故 rc.5 是 0.2.2 线**首个以线尾身份同时占住 `latest`/`next`** 的版本；切换动因官方未在文档说明。

---

## 复核命令

```bash
git fetch https://github.com/deepseek-ai/deepseek-harness.git tag dsh-v0.2.2-rc.5 --no-tags --depth=1

git diff --shortstat dsh-v0.2.2-rc.4 dsh-v0.2.2-rc.5                                  # 433 / +917 / -594
git diff --numstat dsh-v0.2.2-rc.4 dsh-v0.2.2-rc.5 | grep -vc 'package\.json$'        # 53 实质文件
git rev-parse dsh-v0.2.2-rc.4:packages/boot/app-boot/src/plugin-compatibility.ts \
              dsh-v0.2.2-rc.5:packages/boot/app-boot/src/plugin-compatibility.ts       # 同 blob 2e4ca5736a77
git diff dsh-v0.2.2-rc.4 dsh-v0.2.2-rc.5 -- packages/bundle/base/cordis.patch.yml     # 删 searchProvider 行
git diff dsh-v0.2.2-rc.4 dsh-v0.2.2-rc.5 -- packages/web/web/src/index.ts             # +48/-?：路由偏好
git diff dsh-v0.2.2-rc.4 dsh-v0.2.2-rc.5 -- packages/web/web/src/types.ts             # +6：llmProvider 字段
git diff dsh-v0.2.2-rc.4 dsh-v0.2.2-rc.5 -- packages/web/tool-web/src/search.ts       # +11/-?：填 llmProvider
git diff dsh-v0.2.2-rc.4 dsh-v0.2.2-rc.5 -- packages/client/ui-settings-web-search/src/client/locales.ts   # providerLegacy 8 语改名 + searchAutoHint
git show dsh-v0.2.2-rc.5:docs/upgrade-guide/v0.2.2-rc.4/web-search-deepseek-model-default/guide.zh.md
git ls-tree -r --name-only dsh-v0.2.2-rc.5 -- docs/upgrade-guide | grep -c 'guide\.md$'   # 145（rc.4 为 144）
npm view @deepseek-ai/dsh dist-tags --registry=https://registry.npmjs.org --json          # next=0.2.2-rc.5, latest=0.2.2-rc.5（2026-11-19 起）
```

---

## 时间线定位

- 0.2.2 线：`alpha.2`（10-27）→ `alpha.3`（11-03）→ `rc.1`（11-04，11-04～11-19 间为 `latest`）→ `rc.2`（11-12，大重构车）→ `rc.3`（11-13，小补丁车）→ [`rc.4`](../v0.2.2-rc.4/README.md)（11-17，`CONTENT_REFUSED`）→ **`rc.5`（11-18，本车，线尾；11-19 起 `latest`）**。
- 本车是 0.2.2 线**首个改动出厂组合默认值**的车：`capability-seams` / slot / 持久化 / 闸门 / vendor 全零，但**运行时默认路径翻转**——这类"缝语义变而缝表不变"的变更，正是 0.2.2-migration 里"导出面/语义删除对差分法不可见"教训的又一实例。
