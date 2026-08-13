# Artifacts and attachments
Active contributors: Zachary BENSALEM


Attachments are durable uploaded files staged for a Run before execution. Artifacts are published Run outputs with verified bytes at a UUID-unique durable path, published only at Turn Commit. Artifact Candidates are private Run outputs staged for that promotion. The two are distinct: an Attachment is input, an Artifact is output, and neither is deletable or editable by model tools.

## Purpose

Attachments move user-supplied files into the Workspace Volume Scope before a Run so the RLM's tools can read them. Artifacts move verified Run output out of the private Run into durable Session history, and expose it to clients through a read-only route. `src/fleet_rlm/artifacts/promotion.py` holds pure policy that only permits an Artifact to enter durable storage through the atomic Turn Commit path, not through any model-facing tool.

## Object model

`src/fleet_rlm/files/models.py` defines attachments:

- **AttachmentUpload**: `filename`, optional `content_type`, and an async byte `source`.
- **AttachmentRef**: safe public metadata: `id`, `filename`, `content_type`, `byte_size`, `checksum_sha256`.
- **AttachmentRun**: the `session_id`/`run_id` a set of Attachments is prepared for.
- **StagedAttachment**: the logical sandbox/volume path (`sandbox_path`) for one Attachment.
- **PreparedAttachment(s)**: authorized, integrity-checked metadata ready for one Run.
- **RunAttachmentSink**: private write/remove byte access scoped to the Run environment.

`src/fleet_rlm/artifacts/models.py` defines artifacts:

- **ArtifactKind**: `text`, `markdown`, or `json`, with fixed media types and extensions.
- **ArtifactAccess**: the scope (`user_id`, `workspace_id`) guarding read and promotion.
- **ArtifactRef**: safe metadata returned to clients: `id`, `session_id`, `run_id`, `kind`, `title`, `media_type`, `byte_size`, `checksum_sha256`.
- **ArtifactCandidate**: private Run output with ownership fields, staging and durable paths, size, and checksum, that becomes an Artifact only through commit.
- **ArtifactContent**: `ArtifactRef` plus verified `data` bytes.

`src/fleet_rlm/artifacts/promotion.py` defines `ArtifactPromotion.validate()` and `PromotedArtifact`, which enforces unique IDs, unique paths, distinct staging vs durable paths, path safety (no `..`, no backslashes, no NUL), and a bounded size and 64-hex checksum.

## Where it appears

| System | Appearance |
| --- | --- |
| Upload | Attachment upload and integrity flow in `src/fleet_rlm/files/lifecycle.py` (`AttachmentLifecycleService`). |
| HTTP routes | `src/fleet_rlm/api/routes/attachments.py`; `GET /api/artifacts/{id}` and `/content` in `src/fleet_rlm/api/routes/artifacts.py`. |
| Turn input | Attachment IDs bound into `TurnInput` (`src/fleet_rlm/sessions/models.py`). |
| Commit | Promotion runs inside the atomic state transaction in `src/fleet_rlm/artifacts/promotion.py` and `src/fleet_rlm/persistence/repositories/run_final_state.py`. |
| Durable parts | `ArtifactPart` in `src/fleet_rlm/sessions/committed_turn.py` records published artifacts. |
| Runtime Events | `artifact.created` events over SSE (`src/fleet_rlm/rlm/events.py`). |

## How it flows

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Attachments route
    participant L as AttachmentLifecycleService
    participant V as Workspace Volume
    participant R as Run
    participant P as Promotion

    C->>A: upload file
    A->>L: upload() writes blob, verifies sha256
    L->>V: write blob bytes (before metadata)
    R->>L: prepare_run() reads + stages attachments
    R->>P: ArtifactCandidate batch
    P->>P: validate() ownership/path/size
    R->>V: verify + promote bytes to durable path
    R-->>C: artifact.created* then run.completed
    C->>A: GET /api/artifacts/{id}/content (verified bytes)
```

Invariants: Attachments are written to the volume before their metadata; Artifact Candidates are private until verified bytes reach a UUID-unique durable path; and an Artifact is never published by a model tool, only by Turn Commit.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/files/models.py` | Attachment domain types and sinks. |
| `src/fleet_rlm/files/lifecycle.py` | Upload, authorization, integrity, and staging lifecycle. |
| `src/fleet_rlm/artifacts/models.py` | Artifact refs, candidates, and content types. |
| `src/fleet_rlm/artifacts/promotion.py` | Pure candidate promotion and validation policy. |
| `src/fleet_rlm/api/routes/attachments.py` | Attachment upload/metadata routes. |
| `src/fleet_rlm/api/routes/artifacts.py` | Verified artifact metadata and content routes. |
| `src/fleet_rlm/persistence/repositories/run_final_state.py` | Artifact rows written at commit. |

See also [Artifacts](systems--artifacts) and [Turn pipeline](systems--turn-pipeline) for implementation depth.
