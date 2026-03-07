# paper-review-pipeline

[中文](README.md) | English

This is a standalone spin-out from [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook), focused on one thing:
**a stable local review pipeline for AI / ML papers, including section review, issue grading, citation integrity checks, and rebuttal preparation.**

It is not an automatic research engine and not a magic “make my paper strong” button. It is better understood as a structured paper QA workflow.

## When to Use It

- Your paper draft is mostly there and needs a systematic local review pass
- You want findings grouped into `P0 / P1 / P2`, not just a pile of comments
- You want section-by-section review across abstract, introduction, method, experiments, and analysis
- You are preparing rebuttal / review responses
- You want one more pass on citation integrity and claim support before submission

## Repository Contents

- [`SKILL.md`](SKILL.md): the main entry point
- [`references/`](references): checklists, templates, parallel-review notes, and module references

For the broader context, see:
- Main repo: <https://github.com/cnfjlhj/ai-collab-playbook>
- Main article: <https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md>

## How to Use It

If you already use a skill-based workflow:

1. Place this repository under your skills root with the directory name `paper-review-pipeline`
2. Start with [`SKILL.md`](SKILL.md)
3. Open the files in `references/` as needed

If you do not use a skill framework, this repo is still useful as a paper review handbook, especially:

- [`references/section-review-checklist.md`](references/section-review-checklist.md)
- [`references/p0-p2-taxonomy.md`](references/p0-p2-taxonomy.md)
- [`references/citation-integrity.md`](references/citation-integrity.md)
- [`references/rebuttal-workflow.md`](references/rebuttal-workflow.md)

## What It Does Not Try to Do

- It does not fabricate citations or experiments
- It does not automatically turn local review into external submission
- It does not promise to solve every paper-quality problem for you

## Notes

- This standalone repo is meant to make the workflow easier to star, fork, and share on its own.
- The mother repo `ai-collab-playbook` still keeps the long-form context, article, and cross-links to other skills.
