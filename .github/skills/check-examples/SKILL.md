---
name: check-examples
description: Review whether WAF examples and diagrams faithfully illustrate their surrounding guidance. Use for focused example checks or a full content changeset review.
---

# Check examples

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Compare examples, snippets, diagrams, and their labels with the surrounding
explanation and intended scenario. Flag misleading illustration or
contradictions between the visual or example and its explanation. Do not
require an example or diagram where none is needed.

Exclusions: factual product claims in examples are `check-accuracy`; text
alternatives are `check-accessibility`; section organization is
`check-structure`.

Calibration:

- Defect: prose describes one approval path but its diagram shows a different
  path; identify both.
- Clean: an example illustrates the scenario described by its accompanying text.
- Out of scope: an API behavior in the example contradicts GitHub Docs;
  `check-accuracy` owns it.
