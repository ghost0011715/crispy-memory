---
name: foundation-dialects
description: >
  Dialect layer. Use when tagging Arabic varieties or when a lexicon line
  has no dialect source.
metadata:
  short-description: "Layer 7 of 11: dialects need a source"
  layer: 7
---

# Dialects

A dialect form is a lexicon row with `dialect_id`, the raw form, the match form, and a `source_id`. No source means the row stays `UNRESOLVED`.

Do not translate a dialect line into formal Arabic and then delete the dialect line. Translation is layer 8 and stores a link, not a replacement.

Do not invent a dialect reading to fill a storyboard. Missing dialect data is `PARTIAL`.

Persona speech patterns stay attached to the dialect row.
