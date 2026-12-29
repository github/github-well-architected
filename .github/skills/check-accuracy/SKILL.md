---
name: check-accuracy
description: Review factual claims, evidence, terminology, and GitHub platform availability in WAF content. Use for focused accuracy checks or a full content changeset review.
---

# Check accuracy

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Identify material claims in the scoped changes, including examples, product
names, prerequisites, defaults, and platform, version, or plan constraints.
Compare them with authoritative, current sources such as GitHub Docs, GitHub
Learn, GitHub Blog, or an appropriate primary industry source. Check whether
the cited source actually supports the claim and scope. If evidence cannot be
obtained, identify the exact claim and source needed; do not call it false.

Exclusions: whether an example illustrates the prose is `check-examples`;
cross-article disagreement is `check-consistency`; rendered internal links are
HTML Proofer. Review does not verify external URL reachability; report it as a
limitation when relevant.

Calibration:

- Defect: a claim contradicts a cited authoritative source; quote both.
- Clean: a scoped claim is supported by its authoritative source.
- Out of scope: a correct diagram depicts a different scenario than the text;
  `check-examples` owns it.
