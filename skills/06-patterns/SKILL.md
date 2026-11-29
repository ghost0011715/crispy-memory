---
name: foundation-patterns
description: >
  Pattern layer. Use for dialogue, question, and repair patterns that must
  stay tagged by dialect and persona.
metadata:
  short-description: "Layer 6 of 11: tagged patterns, not loose prompts"
  layer: 6
---

# Patterns

Every pattern carries a dialect tag and a persona tag. A pattern with neither is not promotable.

`PERSONA`, `AGENT`, `AVATAR`, and `ACTOR` are different objects. A persona pattern does not create an agent and does not authorize avatar generation.

Generation patterns that only say "realistic" or "sharp detailed photograph" are rejected. Name the hard part: stone edges, one light direction, visible fingers.

Patterns start `pending_review`. Exact duplicate pattern text is stored once, by SHA-256, with both source ids kept.
