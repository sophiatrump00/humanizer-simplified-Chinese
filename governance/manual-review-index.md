# Manual Review Index

Track files that require manual Chinese readability review.

## 状态说明

- `pending`：待审核
- `passed`：审核通过
- `failed`：审核未通过，需修订

---

## 审核队列

| 文件 | 审核原因 | 状态 | 审核人 | 日期 | 得分 |
|-----|---------|------|-------|------|------|
| layers/03-zh-localization.md | 本地化层策略文件，初版中文适配须人工验证 | pending | | | |
| governance/sample-review-v1.md | 20条改写样本须人工评分，评分结果决定 v1.0.0 是否发版 | pending | | | |
| samples/zh-random-samples/README.md | 采样与评分工作流需评审人确认 | pending | | | |


## 审核历史

| 文件 | 审核人 | 日期 | 结论 | 备注 |
|-----|-------|------|------|------|
| skill-v1.md
 [ ] skill-v1.md

## 发版前检查

v1.0.0 发版前，以下条目须全部变为 `passed`：

- [ ] SKILL.md
- [ ] governance/sample-review-v1.md（20样本平均分 ≥ 40/50）
- [ ] layers/03-zh-localization.md
