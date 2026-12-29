---
name: check-consistency
description: Review cross-article consistency, reuse, and WAF content alignment. Use for focused consistency checks or a full content changeset review.
---

# Check consistency

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Compare scoped content with relevant linked or otherwise identified WAF
articles, checklists, principles, and release notes. Identify contradictory
guidance in the same context, substantial standalone duplication, or material
alignment gaps; quote both sides and account for differing scopes. Prefer an
existing owner and cross-reference when appropriate. Do not scan the whole
library by default.

Exclusions: factual truth is `check-accuracy`; within-article structure is
`check-structure`; WAF contribution is `check-purpose`; rendered internal link
resolution is HTML Proofer.

Calibration:

- Defect: two related articles prescribe opposite approaches for the same
  scenario without explaining different conditions; quote both.
- Clean: a brief summary links to the detailed owner and agrees with it.
- Out of scope: a standalone feature list adds no WAF value; `check-purpose` owns it.
