---
name: foundation-sentence
description: >
  Sentence layer. Use when building atomic meaning units or refusing to send
  raw story text straight to a generator.
metadata:
  short-description: "Layer 5 of 11: sentences become WHAT WHERE HOW"
  layer: 5
---

# Sentence

A sentence that will be reused is a capsule: `WHAT | WHERE | HOW_TO_USE`.

Raw story text is not a prompt. It becomes `StoryIR` first. `StoryIR` is not a storyboard. They keep different ids.

A shot hangs off a beat. Camera words go in `camera_plan`, not inside the actor action.

If the margin between two readings is under 0.15, or confidence is under 0.75, the state is `PENDING_HUMAN_REVIEW`.
