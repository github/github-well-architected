---
name: check-audience
description: Review audience fit, taxonomy, and front-matter metadata for WAF content. Use for focused audience checks or a full content changeset review.
---

# Check audience

Read the `Content review result contract` in `.github/instructions/content.instructions.md` before evaluating; if unreadable, return `blocked/unverified`.

Use the scoped changes, article type, and `docs/taxonomies.md` to identify
the evidenced audience and its decisions, prior knowledge, and operating
context. Check that the depth and semantic taxonomy tags match what the article
actually covers. Check taxonomy values against `docs/taxonomies.md` and
front-matter fields against the nearest applicable `schema.json` and
`docs/contributing-learn.md`, reusing schema validation when available. Check
whether supplied author entries are complete and whether draft status is
intentional; do not make optional fields mandatory. Do not assume every reader
is an administrator. If intent or the audience cannot be established, identify
the missing decision.

Exclusions: platform availability is `check-accuracy`; inclusive language is
`check-accessibility`; syntactic Markdown is `tools/lint`.

Calibration:

- Defect: an article tagged for developers assumes only enterprise-owner
  authority and provides no developer decision; flag the mismatch.
- Clean: an article's explanation and tags fit its stated audience.
- Defect: a taxonomy value is absent from the canonical list; identify the value.
- Out of scope: a supported GitHub feature claim is false; `check-accuracy` owns it.
