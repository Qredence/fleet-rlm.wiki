# Attachments
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/attachments/` owns durable user-uploaded inputs. It validates filenames and byte limits, computes SHA-256 checksums, persists metadata through a catalog, stores bytes through a private blob gateway, and stages authorized inputs for a Run. Attachment bytes are never exposed as provider paths or public exception text.

## Directory layout

```text
src/fleet_rlm/attachments/
├── models.py       # access, upload, reference, staging, and sink values
├── lifecycle.py    # AttachmentLifecycleService and lifecycle protocols
├── safety.py       # filename and size validation
├── paths.py        # host and Workspace Volume path policies
├── tools.py        # Run-bound attachment read Tool host
├── local_catalog.py# local metadata/blob adapters
└── errors.py       # closed Attachment error family
```

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `AttachmentUpload` | `src/fleet_rlm/attachments/models.py` | Streaming upload input with filename, content type, and byte source |
| `AttachmentRef` | `src/fleet_rlm/attachments/models.py` | Public-safe metadata including id, size, and checksum |
| `AttachmentLifecycleService` | `src/fleet_rlm/attachments/lifecycle.py` | Upload, authorization, integrity, and Run staging authority |
| `AttachmentPathPolicy` | `src/fleet_rlm/attachments/paths.py` | Maps metadata and staging identities to controlled logical paths |
| `AttachmentToolHost` | `src/fleet_rlm/attachments/tools.py` | Exposes authorized attachment reads to the RLM |
| `AttachmentCatalog` | `src/fleet_rlm/attachments/lifecycle.py` | Persistence port implemented by local and SQL adapters |

## How it works

```mermaid
graph LR
    Upload["POST /api/attachments"] --> Validate["filename + size validation"]
    Validate --> Hash["stream + SHA-256"]
    Hash --> Blob["private blob gateway"]
    Hash --> Catalog["attachment catalog"]
    Catalog --> Ref["AttachmentRef"]
    Ref --> Prep["Turn preparation reauthorization"]
    Prep --> Stage["Run-scoped staging"]
    Stage --> Tools["AttachmentToolHost"]
```

The API route in `src/fleet_rlm/api/routes/attachments.py` accepts one multipart file and calls the lifecycle service through composition. `src/fleet_rlm/attachments/safety.py` rejects unsafe names and oversized uploads before storage. The service writes the bytes and metadata in an order that preserves integrity; the stored reference remains private.

At Turn preparation, selected IDs are checked against the deterministic User and Workspace scope, then staged into a Run-controlled location through `RunAttachmentSink`. The Tool host checks authorization again for every read and projects only bounded metadata and content according to the Runtime Event view. A missing, invalid, or corrupted attachment fails the relevant operation without leaking storage details.

## Integration points

- API transport: `src/fleet_rlm/api/routes/attachments.py` exposes upload and metadata lookup.
- Persistence: `src/fleet_rlm/persistence/repositories/attachments.py` stores metadata when SQL composition is active.
- Storage: `src/fleet_rlm/workspace/storage.py` and local adapters hold bytes behind the attachment gateway.
- Turn preparation: `src/fleet_rlm/chat/preparation.py` authorizes and stages selected inputs.
- RLM tools and events: `src/fleet_rlm/attachments/tools.py` and `src/fleet_rlm/rlm/events.py`.

See [artifacts and attachments](primitives--artifacts-and-attachments) for shared value objects and [the Turn pipeline](turn-pipeline/preparation.md) for staging order.

## Entry points for modification

Change validation or filename rules in `src/fleet_rlm/attachments/safety.py`. Change storage identity or staging paths in `src/fleet_rlm/attachments/paths.py`, and change upload/authorization ordering in `src/fleet_rlm/attachments/lifecycle.py`. Public response changes require the API contract and generated artifacts to be synchronized.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/attachments/lifecycle.py` | Attachment lifecycle service |
| `src/fleet_rlm/attachments/models.py` | Upload, reference, access, and staging values |
| `src/fleet_rlm/attachments/safety.py` | Filename and byte validation |
| `src/fleet_rlm/attachments/tools.py` | RLM-facing read tools |
| `src/fleet_rlm/api/routes/attachments.py` | HTTP upload and metadata routes |
| `src/fleet_rlm/persistence/repositories/attachments.py` | SQL metadata catalog |
