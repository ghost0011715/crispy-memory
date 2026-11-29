---
name: foundation-evidence
description: >
  Evidence and review. Use when a run is called verified, when a hash matches,
  or when a frame is proposed for training.
metadata:
  short-description: "Layer 10 of 11: a hash is not a visual pass"
  layer: 10
---

# Evidence

Proof states are only `PROVEN`, `PARTIAL`, and `UNRESOLVED`.

Locks on every evidence and corpus table:

```sql
gold_write INTEGER NOT NULL DEFAULT 0 CHECK (gold_write = 0)
direct_execution INTEGER NOT NULL DEFAULT 0 CHECK (direct_execution = 0)
```

`review_required` defaults to 1. Nothing in this layer sets `gold_write` to 1.

These do not count as proof:

- The file exists.
- Output `sha256` matches the declared hash.
- Width and height match the request.
- `technical_verified = true` while `producer_evidence` is null.
- `reviewed_candidate` after `FRAMING_MISMATCH`.
- A process exit code.

Those records stay `PARTIAL`. Training eligibility stays 0.

A generation proof needs, each with its own hash:

1. Checkpoint identity from layer 9.
2. The request: width, height, steps, cfg, sampler, prompt, negative prompt.
3. `pose_condition` when the job claims pose control. A missing pose file is `BLOCKED`.
4. Framing readback against the requested center, with a numeric error.
5. Human review before any training copy.

A repaired image that still hides fingers or leaves a strap unattached is `PARTIAL`.

Silver requires `readback_verified = 1` recomputed from the stored fields. Mismatch is `REPAIR`.
