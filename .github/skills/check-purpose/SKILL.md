---
name: check-purpose
description: Review whether WAF content advances a relevant framework principle or outcome beyond feature description. Use for focused purpose checks or a full content changeset review.
---

# Check purpose

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Given the scoped changes and article context, compare the contribution with
`docs/framework-overview.md`. Determine whether it connects the topic to a
relevant WAF principle or outcome and adds design value beyond a feature
summary or implementation instructions. Do not require novelty for its own
sake or a new section when the contribution is clear in context.

Exclusions: choice reasoning belongs to `check-decisions`; duplicate guidance
between WAF articles belongs to `check-consistency`; accuracy of claims belongs
to `check-accuracy`.

Calibration:

- Defect: a feature list has no relevant WAF principle or outcome; flag its
  missing framework contribution.
- Clean: a brief article relates a recommendation to a WAF outcome.
- Out of scope: two articles give conflicting advice; `check-consistency` owns it.
