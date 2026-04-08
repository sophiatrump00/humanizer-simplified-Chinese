# humanizer-simplified-Chinese

简体中文去 AI 腔改写规则集，融合 Wikipedia:Signs of AI writing、humanizer、stop-slop 三大上游，专为中文场景重写。

- **上游基线**：
	- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
	- [blader/humanizer](https://github.com/blader/humanizer) v2.5.1-snapshot-2026-04-08
	- [hvpandya/stop-slop](https://github.com/hvpandya/stop-slop) main-snapshot-2026-04-08

- **本项目特色**：
	- 全面覆盖上游 38 条规则，合并同类项，补充 7 条中文特有 AI 腔
	- 提供两套规则体系：
		- v1（skill-v1.md）：忠实翻译+本地化，便于同步上游
		- v2（SKILL-v2.md）：三问七腔，极简可用，文档本身示范人类写作风格
	- 20 条分层样本，人工评分门禁，治理流程透明
	- 英文/中文 companion prompt，适配 ChatGPT、Claude、Gemini 等

---

## 快速使用

### 1. 作为 AI 工具技能文件

- 推荐加载 `SKILL-v2.md`，更短、易用、覆盖面不减
- 需与 AI 工具（如 Claude Code、opencode）配合，按工具指引导入
- v1 规则（skill-v1.md）保留，供同步和溯源

### 2. 直接用英文/中文提示词

- 复制 `samples/companion-prompt-en.md` 或 `samples/companion-prompt-zh.md` 里的提示词，粘贴到系统提示框即可
- 适合不支持技能文件的场景

### 3. 人工审校/质量门禁

- 参考 `governance/sample-review-v1.md`，用 20 条样本做人工评分
- 评分标准见 `governance/quality-gates.md`

---

## 规则体系说明

- **skill-v1.md**：上游 38 条规则，内容/语法/风格/交流/填充词/中文特有，逐条映射，便于同步
- **SKILL-v2.md**：三问（谁在说话？有必要说吗？读出声来顺吗？）+ 七腔（连接词堆砌、转折套路、重要性宣告、总结式结尾、泛化主体、文言硬搭、强制编号），极简可用
- **custom-rules/OUR-APPROACH.md**：设计方法论，详细对比 v1/v2 差异
- **upstream/MAPPING-STATUS.md**：每条上游规则与 v1/v2 的映射表，便于追溯和同步

---

## 同步与贡献

- 上游有更新时，先同步 skill-v1.md，再评估 v2 是否需调整
- 贡献建议、bug、样本提交请提 issue 或 PR，需通过人工质量门禁
- 详细流程见 `governance/sync-workflow.md`、`governance/manual-review-index.md`

---

## 目录结构

- skill-v1.md / SKILL-v2.md：两套规则体系
- custom-rules/：方法论、对比、实验性内容
- governance/：质量门禁、同步、人工审校流程
- layers/：上游合并与本地化分层
- samples/：英文/中文提示词、样本
- upstream/：上游快照、映射表

---

## License

MIT

---

> 本项目需通过 20 条样本人工评分门禁，未达标不发版。
