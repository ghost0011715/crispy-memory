---
name: foundation-words
description: >
  Word layer. Use when splitting text into words, storing word_letters,
  or building seq_2, seq_3, and seq_4.
metadata:
  short-description: "Layer 3 of 11: words, letters, and char sequences"
  layer: 3
---

# Words

A word row stores `raw_text`, `normalized_text`, `diacritics_mask`, and `word_letters`. Letters point at registry ids from layer 1.

Emit `seq_2`, `seq_3`, and `seq_4` from the match form only.

New word rows start at `pending_review`. A seed script must not mark a word `approved`.

If two different raw words share one match form, store the collision. Do not keep only the more common one.
