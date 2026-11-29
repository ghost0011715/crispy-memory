---
name: foundation-registry
description: >
  Identifier and symbol registry for Filescanner. Use when minting ids,
  registering letters, digits, or symbols, or when a row has no identity.
metadata:
  short-description: "Layer 1 of 11: ids and the symbol registry"
  layer: 1
---

# Registry

No row without an id. Families:

- Chat: `USR CONVERSATION SESSION MESSAGE REQUEST PROJECT`
- Graph: `INP SRC CONTENT TRANSIT SYMBOL EVIDENCE TICKET OPERATION`
- Brain: `CYC AMU CAMU WGT WPOS OBS`
- Transit counters per real type (`Txt Py Pdf Word Excel Wav Mp4 Sqlite`). Counters never renumber and never share a sequence.

`SOURCE_ID` is `SRC-` plus 12 hex chars of the SHA-256 of the cleaned text.

Register Arabic letters with their forms, Eastern and Persian digits, Latin, and punctuation as separate rows. A digit unification rule is not a deletion of the original glyph.

Banned names are rewritten and the hit is stored, longest key first:

| Legacy | Canonical |
| --- | --- |
| `c:\mybrain-unified-system` | `C:\unified_ai_system` |
| `caltheeb` | `TheWolf_QQSS` |
| `altheeb` | `TheWolf` |
| `novadesk` | `NOVA` |
| `dheeb` | `TheWolf` |
| `mybrain` | `Filescanner system` |

Do not mint a production id from a path that was not read.
