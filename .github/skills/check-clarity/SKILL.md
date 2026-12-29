---
name: check-clarity
description: Review wording for precision, concision, and unambiguous expression in WAF content. Use for focused clarity checks or a full content changeset review.
---

# Check clarity

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Read the scoped passages in context. Identify ambiguous wording, unnecessary
verbosity, or inconsistent expression that changes or obscures meaning.
Suggest concise wording only when the intended meaning is supported. Apply
documented style guidance, including sentence-case headings, without treating
personal preferences as defects. Own consistent expression of the same term
within a passage; correct canonical product naming belongs to accuracy.

Exclusions: section flow and repetition are `check-structure`; accurate product
naming is `check-accuracy`; inclusive language is `check-accessibility`.

Calibration:

- Defect: "it applies to them" has multiple plausible referents; identify them
  and request the intended referent if context does not resolve it.
- Clean: a concise sentence has a clear subject and recommendation.
- Out of scope: a heading promises a topic its section does not cover;
  `check-structure` owns it.
