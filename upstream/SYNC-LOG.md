# Upstream Sync Log

Record every upstream sync event.

## 上游仓库基准信息

| 上游项目 | 仓库 URL | 快照标识 | 快照日期 | 获取方式 |
|---------|---------|---------|---------|---------|
| humanizer | https://github.com/blader/humanizer | v2.5.1-snapshot-2026-04-08 | 2026-04-08 | ZIP 下载，解压至 `humanizer-main/humanizer-main/` |
| stop-slop | https://github.com/hvpandya/stop-slop | main-snapshot-2026-04-08 | 2026-04-08 | ZIP 下载，解压至 `stop-slop-main/stop-slop-main/` |

**注：** 本项目以 ZIP 快照方式导入上游，不含 git 历史。上游版本以 `{项目}-snapshot-{日期}` 格式追踪。
后续同步时需手动比较文件差异并更新下表。

---

## 同步事件记录

| 日期 | 来源 | 上游参考版本 | 负责人 | 状态 | 覆盖范围摘要 | 备注 |
|------|------|------------|-------|------|------------|------|
| 2026-04-08 | humanizer | v2.5.1-snapshot-2026-04-08 | — | completed | 导入全部文件：SKILL.md（29条模式 + 语气校准 + 反AI审校流程 + 完整示例）、README.md、LICENSE；所有规则映射见 MAPPING-STATUS.md | 初始导入，建立基准快照 |
| 2026-04-08 | stop-slop | main-snapshot-2026-04-08 | — | completed | 导入全部文件：SKILL.md（8条核心规则 + 快速检查清单 + 评分表）、references/phrases.md（喉咙清嗓短语 + 强调拐杖词 + 商业术语 + 副词列表）、references/structures.md（二元对比 + 否定列举 + 戏剧性分段 + 修辞性设置 + 假主体）、references/examples.md、README.md、LICENSE；所有规则映射见 MAPPING-STATUS.md | 初始导入，建立基准快照 |

---

## 待同步事项

下次同步前，访问以下 URL 检查是否有新 commit：

- humanizer：https://github.com/blader/humanizer/commits/main
- stop-slop：https://github.com/hvpandya/stop-slop/commits/main

如上游有更新，按 `governance/sync-workflow.md` 中的流程操作，并在本文件新增一行记录。
