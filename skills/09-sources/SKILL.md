---
name: foundation-sources
description: >
  Source registration. Use before trusting a path, a Drive link, a checkpoint,
  or a folder listing.
metadata:
  short-description: "Layer 9 of 11: no source without a fingerprint"
  layer: 9
---

# Sources

Register a source before any evidence row points at it. Required fields: `source_key` unique, `path` or URL, `sha256`, `source_type`, `size_bytes`, `created_at`.

- A Drive link is not a read. Record `UNREAD` until bytes are fetched and hashed.
- A folder title is not a file list. `stable_diffusion_webui`, `qqss_vision_runtime`, and `shared` were seen as folder titles only.
- Do not claim a jsonl, chat archive, or weight file was inspected if only its name came back.
- `juggernautXL_v8Rundiffusion.safetensors`, 7105348592 bytes, SHA-256 `aeb7e9e6897a1e58b10494bd989d001e3d4bc9b634633cd7b559838f612c2867`. Verified production checkpoint.
- `sd_xl_base_1.0.safetensors`, 6938078334 bytes, SHA-256 `31e35c80fc4829d14f90153f4c74cd59c90b779f6afe05a74cd6120b893f7e5b`. Different model. Do not substitute it.
- `config.json` with `_class_name = T2IAdapter` is an adapter, not a checkpoint.
- Empty files and files whose body is a `.gitignore` stay sources, with status `EMPTY` or `MISNAMED`.

Originals stay frozen. Cleaning writes a second object.
