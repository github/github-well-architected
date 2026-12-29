---
name: check-actionability
description: Review whether WAF readers can adapt recommendations and find implementation guidance. Use for focused actionability checks or a full content changeset review.
---

# Check actionability

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

For the scoped recommendation, determine whether readers can identify the
conceptual approach, relevant prerequisites, and practical considerations for
adapting it. Check for an appropriate authoritative implementation reference
where mechanics are needed. Prefer linking to GitHub Docs over configuration
walkthroughs; do not invent settings or require arbitrary values.

Exclusions: rationale and choice among alternatives are `check-decisions`;
success signals are `check-outcomes`; source truth is `check-accuracy`.

Calibration:

- Defect: "configure the appropriate approach" names no approach or route to
  implementation; flag the missing practical direction.
- Clean: a named approach can be adapted and links to relevant implementation guidance.
- Out of scope: no reason is given for selecting a named approach;
  `check-decisions` owns it.
