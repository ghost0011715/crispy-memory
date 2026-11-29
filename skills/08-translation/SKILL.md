---
name: foundation-translation
description: >
  Translation links. Use when connecting two language forms without
  overwriting either side.
metadata:
  short-description: "Layer 8 of 11: links, not overwrites"
  layer: 8
---

# Translation

A translation is a link: `left_id`, `right_id`, `direction`, `source_id`, `state`.

Never overwrite `raw_text` with the translation. Never map ta marbuta to ha to force a match.

Machine output starts at `pending_review`. It is not evidence. Evidence is a reviewed link with `readback_verified = 1`.

If the two sides collide under the script rules, store the collision id on the link.
