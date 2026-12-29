---
name: check-decisions
description: Review architectural decision rationale, applicability, alternatives, and trade-offs in WAF content. Use for focused decision checks or a full content changeset review.
---

# Check decisions

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

For decisions affected by the scoped changes, examine why a recommendation
fits its context and whether material assumptions, risks, trade-offs,
alternatives, and exceptions are clear enough to avoid a misleading universal
prescription. Consider the article type and do not demand a comparison when no
material choice exists.

Exclusions: factual product claims are `check-accuracy`; practical adaptation
and implementation references are `check-actionability`; framework-level
contribution is `check-purpose`.

Calibration:

- Defect: an approach is presented as universally appropriate despite a stated
  constraint that makes it unsuitable; flag the missing condition.
- Clean: a recommendation explains its applicable context and material trade-off.
- Out of scope: the chosen approach has no discoverable implementation link;
  `check-actionability` owns it.
