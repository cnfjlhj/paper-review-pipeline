# paper-review-pipeline

[中文] | [English](README.en.md)

这是一个从 [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook) 里拆出来的独立 skill 仓，聚焦一件事：
**把 AI / ML 论文的本地自审、问题分级、引用完整性检查、以及 rebuttal 准备收成一条更稳定的 review pipeline。**

它不是自动做研究的系统，也不是“把论文丢进去就一定变强”的黑箱工具；更像是一套对论文进行系统体检的工作流。

## 适用场景

- 论文主体已经成形，需要系统自审
- 想把问题按 `P0 / P1 / P2` 分级，而不是只收一堆零散意见
- 想单独检查 abstract、introduction、method、experiments、analysis 等部分
- 准备 rebuttal / review response，需要一套更稳定的回应框架
- 提交前想再过一遍引用完整性与 claim support

## 仓库内容

- [`SKILL.md`](SKILL.md)：主 skill 入口
- [`references/`](references)：配套清单、模板、并行流程与模块化参考

这里保留的是当前公开版完整内容；如果你只是想先在母仓里看简介，可以回到主仓：
- 主仓首页：<https://github.com/cnfjlhj/ai-collab-playbook>
- 主文章：<https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md>

## 怎么使用

如果你本来就在使用 skill 工作流：

1. 把这个仓库放进你的 skills 根目录，目录名保持为 `paper-review-pipeline`
2. 先读 [`SKILL.md`](SKILL.md)
3. 按需再进入 `references/` 下的清单、模板和模块说明

如果你不是按 skill 体系在用，这个仓也依然可以直接当作论文自审手册来读，尤其是：

- [`references/section-review-checklist.md`](references/section-review-checklist.md)
- [`references/p0-p2-taxonomy.md`](references/p0-p2-taxonomy.md)
- [`references/citation-integrity.md`](references/citation-integrity.md)
- [`references/rebuttal-workflow.md`](references/rebuttal-workflow.md)

## 这不是它要做的事

- 不替你编造引用或实验
- 不自动把本地 review 变成外部提交
- 不承诺替你解决所有论文质量问题

## 备注

- 这个独立仓优先服务“单独 star / 单独 fork / 单独引用”这类场景。
- 母仓 `ai-collab-playbook` 继续保留总览、文章和与其它 skill 的关系说明。
