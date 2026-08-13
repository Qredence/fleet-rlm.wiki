# Artifacts
Active contributors: Zachary BENSALEM


## Purpose

This page covers durable generated output in `src/fleet_rlm/artifacts/`: the lifecycle from private Artifact Candidate to committed Artifact, integrity-checked content reads, and the durability and orphan semantics of the blob store. An Artifact Candidate is private Run output. It becomes a public Artifact only when a successful Turn Commit promotes it, because Turn Commit is the single publication boundary. There is no public Artifact creation endpoint.

## Directory layout

```
src/fleet_rlm/artifacts/
├── __init__.py
├── errors.py                 # ArtifactError, ArtifactNotFoundError, ArtifactValidationError
├── local_catalog.py          # LocalArtifactCatalog + reader/blob adapters
├── models.py                 # ArtifactCandidate, ArtifactRef, ArtifactAccess, ArtifactContent
├── promotion.py              # ArtifactPromotion policy, PromotedArtifact, RunArtifactSink
├── reader.py                 # ArtifactReader + catalog/blob gateway protocols
├── safety.py                 # kind/title/size/content validation
└── workspace_storage.py      # WorkspaceArtifactBlobGateway over mounted Volume
```

The HTTP surface is `src/fleet_rlm/api/routes/artifacts.py` (metadata and content download only).

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `ArtifactCandidate` | `src/fleet_rlm/artifacts/models.py` | Private Run output: id, ownership, kind, title, media type, size, checksum, staging and durable paths. |
| `ArtifactRef` | `src/fleet_rlm/artifacts/models.py` | Safe metadata returned to API clients and Turn context; never exposes host paths. |
| `ArtifactPromotion` | `src/fleet_rlm/artifacts/promotion.py` | Pure policy validating one complete candidate batch before durable byte writes. |
| `PromotedArtifact` | `src/fleet_rlm/artifacts/promotion.py` | Private publication metadata passed into the atomic state transaction. |
| `RunArtifactSink` | `src/fleet_rlm/artifacts/promotion.py` | Private bounded byte access scoped to one acquired Run environment. |
| `LocalArtifactCatalog` | `src/fleet_rlm/artifacts/local_catalog.py` | Atomic local blob store; writes blob plus `.meta.json` under a session write guard. |
| `LocalArtifactReaderCatalog` | `src/fleet_rlm/artifacts/local_catalog.py` | Async `ArtifactCatalog` adapter over the local catalog. |
| `LocalArtifactBlobGateway` | `src/fleet_rlm/artifacts/local_catalog.py` | Resolves opaque local storage references without exposing host paths. |
| `ArtifactReader` | `src/fleet_rlm/artifacts/reader.py` | Authorized, integrity-checked reads of committed metadata and content. |
| `WorkspaceArtifactBlobGateway` | `src/fleet_rlm/artifacts/workspace_storage.py` | Reads artifact bytes from mounted Workspace Volume storage. |
| `ArtifactContent` | `src/fleet_rlm/artifacts/models.py` | Metadata plus verified bytes for a committed artifact. |

## How it works

A Run stages bytes as private Artifact Candidates. `RunLifecycle.finish()` in `src/fleet_rlm/chat/run_lifecycle.py` owns promotion: it validates the candidate batch through `ArtifactPromotion`, verifies the bytes reach UUID-unique durable paths, and then passes `PromotedArtifact` values into the atomic Turn commit. The commit writes the artifact metadata row and the committed `ArtifactPart` together, so publication and history advance in one transaction.

```mermaid
flowchart TD
    RUN[Run output bytes] --> CAND[ArtifactCandidate<br/>models.py]
    CAND --> PROM[ArtifactPromotion.validate<br/>promotion.py]
    PROM --> CAT[LocalArtifactCatalog.create<br/>local_catalog.py]
    CAT --> VERIFY[bytes at UUID-unique durable path]
    VERIFY --> COMMIT[Atomic Turn Commit<br/>RunLifecycle.finish]
    COMMIT --> PUB[public committed Artifact]
    PUB --> META[GET metadata<br/>routes/artifacts.py]
    PUB --> READ[ArtifactReader.content<br/>reader.py]
    READ --> CHECK[verify byte_size + sha256]
    CHECK --> OUT[download bytes]
```

The catalog stores content as a `.bin` blob and a `.meta.json` record, both under UUID-unique paths, written through a temporary-file plus `os.replace` sequence so the blob is never observed half-written. When a Volume filesystem is configured, the same bytes are also mirrored to Workspace Volume Scope (`artifacts/{id}/blob` and `artifacts/{id}/meta.json`) and the run-scoped logical sandbox path. The record holds private fields (`storage_key`, `sandbox_path`, `volume_blob_path`) that never leave the module.

Reads are integrity-checked. `ArtifactReader.content()` reauthorizes the requester against the stored `user_id`/`workspace_id`, reads the blob, then rejects the result if the byte length or SHA-256 checksum does not match the committed metadata. A mismatch surfaces as `ArtifactNotFoundError`, so a client can never fetch corrupted bytes as a successful download. `src/fleet_rlm/api/routes/artifacts.py` serves metadata at `GET /api/artifacts/{id}` and content at `GET /api/artifacts/{id}/content`, the latter setting `ETag` to the quoted checksum and `X-Content-Type-Options: nosniff`.

Durability and orphans follow from the two-phase design. Metadata commits with the Turn, so a failed metadata commit can leave GC-eligible orphan bytes but never a public row: an artifact row only exists after a committed Turn, and only a committed Turn references its durable paths. Because there is no public create route, all artifacts originate from candidate promotion owned by the lifecycle.

## Integration points

- **Run lifecycle**: `RunLifecycle.finish()` calls `ArtifactPromotion.validate` and owns the atomic commit; see [Turn pipeline](turn-pipeline/index.md).
- **Turn content**: a committed `ArtifactPart` (in `src/fleet_rlm/sessions/assistant_parts.py`) records `artifact_id`, kind, title, media type, size, and checksum inside the committed Turn.
- **Volume layout**: durable paths come from `VolumePaths` in `src/fleet_rlm/files/volume_paths.py`; see [Files and workspace](systems--files-workspace).
- **Attachments**: Attachments are the upload-time counterpart; see [Attachments feature](features--attachments).

## Entry points for modification

- Change candidate validation or size policy in `src/fleet_rlm/artifacts/promotion.py` and `src/fleet_rlm/artifacts/safety.py`.
- Change blob/catalog storage in `src/fleet_rlm/artifacts/local_catalog.py` and `src/fleet_rlm/artifacts/workspace_storage.py`.
- Change read integrity or error mapping in `src/fleet_rlm/artifacts/reader.py` and `src/fleet_rlm/api/routes/artifacts.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/artifacts/models.py` | Candidate, ref, access, and content domain types. |
| `src/fleet_rlm/artifacts/promotion.py` | Candidate validation policy and promotion metadata. |
| `src/fleet_rlm/artifacts/local_catalog.py` | Atomic local blob store and reader/blob adapters. |
| `src/fleet_rlm/artifacts/reader.py` | Authorized, integrity-checked artifact reads. |
| `src/fleet_rlm/artifacts/safety.py` | Kind, title, size, and content validation. |
| `src/fleet_rlm/artifacts/workspace_storage.py` | Volume-backed artifact blob reads. |
| `src/fleet_rlm/api/routes/artifacts.py` | Metadata and content download routes. |
