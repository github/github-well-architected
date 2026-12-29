---
name: check-outcomes
description: Review whether WAF recommendations have observable success signals. Use for focused outcome checks or a full content changeset review.
---

# Check outcomes

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Assess whether the scoped recommendation provides an appropriate observable
checklist item or success signal to assess the intended result. Adapt the
expectation to the article type and scope; a qualitative signal can suffice.
Do not invent measurements, baselines, or targets.

Exclusions: factual support for a claimed metric is `check-accuracy`; choosing
and adapting the approach are `check-decisions` and `check-actionability`.

Calibration:

- Defect: a recommendation promises an outcome but provides no way to observe
  whether it occurred; identify a supported type of signal.
- Clean: an observable check assesses the stated outcome without a made-up target.
- Out of scope: a numeric improvement claim has no source; `check-accuracy` owns it.
