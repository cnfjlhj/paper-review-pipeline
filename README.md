# paper-review-pipeline

中文 · [English](README.en.md)

摘要里写了“同等预算下表现更好”，主表却只给了最终分数。投稿前碰到这种情况，先别忙着润色那句话。得回去看两边各跑了多少次评估，失败的尝试算不算，表里的数字又取自哪个时间点。

这套 AI / ML 论文自审流程从稿件里最重要的几条结论出发，逐条找证据。最后给你两份可以对着改稿的清单。一份按章节标出原句和建议，另一份把最影响论文判断的问题排在前面。

## 拿摘要和主表试一遍

把本仓库放在助手的 skills 目录下，保留目录名 `paper-review-pipeline`。提供论文片段或 LaTeX 源文、目标会议和你最想确认的结论。比如可以这样问。

> 对照摘要、表 1 和实验设置，检查“同等预算”这句话。标出证据位置、还缺哪些记录，以及用现有证据最多能写到哪一步。只做本地自审。

一条示例意见可能长这样。

| 位置 | 级别 | 问题 | 修改与核验 |
| --- | --- | --- | --- |
| 摘要第 2 句、表 1 | P0 | 两列都报了最优分数，但看不出评估次数是否相同 | 核对两边日志，按同一预算截点重算。拿不到记录就删掉“同等预算”的限定，分开报告结果。 |

[P0](references/p0-p2-taxonomy.md) 表示现有材料不足以判断核心结论。P1 会影响读者对结论的信心。P2 留到最后处理，例如图注里的措辞。

## 按手头的事情选

- **自己读稿**　用[分章节清单](references/section-review-checklist.md)和[报告模板](references/report-template.md)做一轮检查。
- **查引用**　按[引文核对说明](references/citation-integrity.md)确认原文是否支持这句话，查不到的先标记待核。
- **写 rebuttal**　把评审原话和字数限制放在一起，按[回应流程](references/rebuttal-workflow.md)区分需要澄清、补证据和修改的地方。
- **全面复查**　[SKILL.md](SKILL.md) 默认按问题选择检查项。指定 [`full-parallel`](references/full-parallel-protocol.md) 可以保留各项独立意见，再汇总分歧。

自审不会自动把 PDF 提交到外部评阅网站。需要另找一份外部意见时，再单独使用 [paperreview](https://github.com/cnfjlhj/paperreview)。

这套流程来自 [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook)。[原文](https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md) 介绍了它在日常科研中的用法。
