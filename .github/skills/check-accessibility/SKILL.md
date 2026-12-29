---
name: check-accessibility
description: Review accessibility of meaning in WAF content, links, images, and language. Use for focused accessibility checks or a full content changeset review.
---

# Check accessibility

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Review the scoped content for descriptive link text, meaningful text
alternatives for visual information, and language that unnecessarily excludes
readers. Consider whether meaning depends only on a visual cue. State when
rendered or assistive-technology behavior was not verified; do not assert
conformance from source text alone.

Exclusions: link resolution is HTML Proofer, not this review; visual
fidelity is `check-examples`; narrative organization is `check-structure`;
audience knowledge is `check-audience`.

Calibration:

- Defect: a link labeled "click here" gives no destination context when read
  alone; suggest descriptive text based on the verified target.
- Clean: a meaningful image has an equivalent text explanation and appropriate alt text.
- Out of scope: a diagram shows the wrong flow; `check-examples` owns it.
