---
name: check-structure
description: Review section coherence and scope of WAF content. Use for focused structure checks or a full content changeset review.
---

# Check structure

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Examine the scoped changes in the surrounding article and applicable archetype.
Check logical flow, heading-to-content alignment, intra-article repetition,
and gaps in the argument. Flag unnecessary breadth or depth when a coherent
related article set would serve readers better; do not impose an arbitrary
length or require irrelevant sections.

Exclusions: sentence wording is `check-clarity`; cross-article duplication is
`check-consistency`; accessible link text and alternatives are
`check-accessibility`; depth appropriate to a reader's knowledge is
`check-audience`; mechanical Markdown is `tools/lint`.

Calibration:

- Defect: a trade-offs heading contains only setup steps; identify the mismatch.
- Clean: a focused section delivers what its heading promises.
- Out of scope: a link says "click here"; `check-accessibility` owns it.
