# dsh-repo 本地内容归档（2026-11-27）

`E:\test\rewrite-agently\dsh-repo` 是 **shallow 浅克隆**（29 个 dsh-v* tag、无 0.2.0 线），
已被完整克隆 `E:\test\rewrite-agently\deepseek-harness`（44 tag、非 shallow）取代并**已删除**。
删前把它的"本地独有内容"归档到这里。

## 里面有什么

| 文件 | 内容 | 何时用 |
|---|---|---|
| `dsh-repo-local-branches-20261127.bundle` | 该仓**全部 5 个分支**的完整对象图（164 MB），`git bundle verify` 已通过 | 需要考古 0.1.5 线或取回本地修复时 |
| 见 `dsh-docs-deliverables/0001-fix-session-*.patch` | 本地修复 `dc4f3684c0 fix(session): contain non-JSON projection values at every carrier`（11 文件） | 该修复**不在上游任何 tag**，只以 patch 形式存在 |

## 本地分支清单（归档时刻）

| 分支 | commit | 说明 |
|---|---|---|
| `fix/session-projection-row-containment` | `3e6cf80a4e` | 本地修复分支（含下面的 fix + 与上游 master 的 merge）；**上游无此修复** |
| `legacy/dsh-v0.1.1-rc.2` | `b150a551b8` | 老线保留分支（内容与同名 tag 一致） |
| `legacy/dsh-v0.1.2-rc.1` | `a66e470204` | 同上 |
| `legacy/dsh-v0.1.5-rc.2` | `fb2c4b9e69` | 同上 |
| `master` | `c291e7961a` | 该浅克隆的 master（落后于完整克隆） |

其中 `legacy/*` 三个分支的内容在完整克隆里都有同名 tag，**只有 `fix/*` 是真正独有**。

## 取回方法

```bash
# 恢复成独立仓
git clone dsh-repo-local-branches-20261127.bundle dsh-repo-restored
cd dsh-repo-restored && git branch -a

# 或只在现有仓里取回那个修复分支
git -C <你的仓> fetch dsh-repo-local-branches-20261127.bundle fix/session-projection-row-containment:fix/session-projection
```

## 为什么删

1. **shallow 会骗人**：缺 object → "找不到该 tag / 该 blob 不在历史里"是假阴性。本项目已因此
   误判过一次（详见 `dsh-docs-deliverables-skill` CHANGELOG 0.2.2「一次被推翻的自我判断」）。
2. **能力重复**：完整克隆有 44 tag ⊇ 这 29 tag，且非 shallow。
3. **占 2.1 GB**：完整克隆 658 MB。

## 另外顺手清掉的东西

- `scripts/staged-lint-probe-3a56fece-97ca-4f2b-afc7-7013db5f52e9.ts`（内容只有
  `export const value={answer:1};`）——一次性 lint 探针残留，无价值，随仓删除。
