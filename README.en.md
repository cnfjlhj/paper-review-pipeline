# paper-review-pipeline

[中文](README.md) · English

The abstract says “better at the same budget.” The main table reports only the best scores. How many evaluations did each method get? Did failed attempts count? At what point did the authors read off the scores?

This self-review workflow for AI and ML papers starts with the claims that matter most and traces each one back to the evidence. You get section notes for editing the manuscript and a separate list of issues ordered by severity.

## Try it on your abstract and main table

Place this repository in your assistant's skills directory under `paper-review-pipeline`. Provide the relevant excerpts or LaTeX source, the target venue and a claim you're unsure about. A first request might look like this.

> Check “at the same budget” against the abstract, Table 1 and the experimental setup. Point to the evidence, identify any missing records and suggest the strongest wording the current results support. Keep the review local.

Here's one possible finding.

| Location | Priority | Problem | Fix and verification |
| --- | --- | --- | --- |
| Abstract, sentence 2 and Table 1 | P0 | Both columns report best scores, but the evaluation counts are missing. | Check both run logs and recompute at a common cutoff. If the logs are unavailable, report the results separately and drop the equal-budget claim. |

The [severity guide](references/p0-p2-taxonomy.md) reserves P0 for issues that block an assessment of the work. P1 affects confidence in the conclusions. P2 covers finishing touches such as caption wording.

## Choose a starting point

- **Reading your own draft** — Use the [section checklist](references/section-review-checklist.md) and [report template](references/report-template.md).
- **Checking a citation** — Follow the [citation guide](references/citation-integrity.md) to see whether the source supports the sentence. Flag anything you can't verify.
- **Preparing a rebuttal** — Bring the exact reviewer comments and word limit to the [response guide](references/rebuttal-workflow.md).
- **Reviewing the entire paper** — [SKILL.md](SKILL.md) selects relevant checks by default. Request [`full-parallel`](references/full-parallel-protocol.md) to keep each review track visible and reconcile disagreements at the end.

The workflow never automatically submits the PDF to a review website. For an external opinion, [paperreview](https://github.com/cnfjlhj/paperreview) is a separate tool.

Part of [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook). The [original essay in Chinese](https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md) explains how this fits into day-to-day research.
