---
name: foundation-script
description: >
  Encoding and script unification. Use for NFC, BOM, diacritics, alef,
  ta marbuta, tatweel, and Eastern or Persian digits.
metadata:
  short-description: "Layer 2 of 11: script unification without silent loss"
  layer: 2
---

# Script

- Decode UTF-8 with `utf-8-sig`. On failure use `errors="replace"` and set `encoding_valid = false`. Never `errors="ignore"`.
- `silent_char_drop_allowed = false`. Keep `raw_text`. The match field is a second column.
- Normalize the match field to NFC.
- Strip diacritics into `diacritics_mask`. Do not destroy the raw copy.
- Drop tatweel from the match field only.
- Map alef variants with hamza or madda to bare alef, and alef maqsura to yeh.
- Never map ta marbuta to ha.
- Map Eastern and Persian digits to `0-9` in the match field only.
- `إذا` and `إذًا` may collide after the mask. Keep both raw text and mask and emit a collision record.
