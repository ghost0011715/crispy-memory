---
name: foundation-runtime
description: >
  Runtime layer for story production and still-image generation. Use when
  running Fooocus, Juggernaut, QQSS pose, or a StoryIR to ProductionPacket
  handoff. Triggers: صورة معدومة, pose_condition, juggernaut, fooocus, cfg, توليد.
metadata:
  short-description: "Layer 11 of 11: generate only inside the evidence gate"
  layer: 11
---

# Runtime

ONE_AGENT states: `READY | READY_LIMITED | BLOCKED | FAILED | REPAIR_REQUIRED | RETEST_REQUIRED`.

A failed point is retested at that same point. No failure means no repair zone.

## Still image

The production checkpoint is Juggernaut XL v8, identity in layer 9. Do not load SDXL base in its place. Do not load the T2I-Adapter as the UNet.

`controlnet.py` and `inpaint.py` raise `NotImplementedError`. Those capabilities stay `BLOCKED`. A txt2img call must not claim pose or inpaint.

If the job is pose-guided, `pose_condition.png` is a required source. Run `RUN-REQ-ZA3EEM-e8caccfeb02b` stays `BLOCKED` until that file is hashed.

Default contract unless the user overrides it:

| Field | Value |
| --- | --- |
| width x height | 832 x 1216, or another pair near one megapixel, both sides divisible by 64 |
| steps | 30 |
| cfg | 4.5, never above 6 for this checkpoint |
| sampler | dpmpp_2m_karras |
| size conditioning | target = original = requested size, crop 0,0 |

Reject 640x512 for this checkpoint. Reject a prompt suffix that adds a second light, or the words "sharp" and "balanced natural light", on top of a light already specified.

Memory policy is one of `pipeline.to("cuda")` or `enable_model_cpu_offload()`, never both. CLIP `position_ids` stay `torch.long`.

## Story handoff

`StoryIR` to `ProductionPacket` to jobs. Persona is not an agent. Camera directives stay in `camera_plan`. A locked shot is not edited. An allowed repair names the frames.

`technical_verified` may be stored. It must not flip `visual_review` off `pending_review`. Weights are not updated from a partial frame. This runtime does not train the 7 GB checkpoint.
