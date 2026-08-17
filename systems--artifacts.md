# Artifacts
Active contributors: Zachary BENSALEM

## Purpose

This page covers durable generated output in `src/fleet_rlm/artifacts/`: Artifact Candidate staging during a Run, verified-bytes promotion at Turn Commit, the public integrity-checked read path, and orphan-byte cleanup eligibility. An Artifact Candidate is private Run output; it becomes a public Artifact only when a successful Turn Commit promotes it, because Turn Commit is the single publication boundary. There is no public Artifact creation endpoint.

## Directory layout

```
src/fleet_rlm/artifacts/
├── __init__.py
├── errors.py                 # ArtifactError, ArtifactNotFoundError, ArtifactValidationError, ArtifactStorageError
├── local_catalog.py          # LocalArtifactCatalog + reader/blob gateway adapters
├── models.py                 # ArtifactCandidate, ArtifactRef, ArtifactAccess, ArtifactContent, CompletedRun
├── promotion.py              # ArtifactPromotion batch policy, PromotedArtifact, RunArtifactSink
├── reader.py                 # ArtifactReader + ArtifactCatalog/ArtifactBlobGateway protocols
├── safety.py                 # kind/title/size/content validation
└── workspace_storage.py      # WorkspaceArtifactBlobGateway over mounted Volume
```

The HTTP surface is `src/fleet_rlm/api/routes/artifacts.py` (metadata and content download only).

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `ArtifactCandidate` | `src/fleet_rlm/artifacts/models.py` | Private Run output: ownership ids, kind, title, media type, size, checksum, staging and durable paths. |
| `ArtifactRef` | `src/fleet_rlm/artifacts/models.py` | Safe metadata returned to API clients; never exposes host paths. |
| `ArtifactPromotion` | `src/fleet_rlm/artifacts/promotion.py` | Pure policy validating one complete candidate batch before durable byte writes. |
| `RunArtifactSink` (Protocol) | `src/fleet_rlm/artifacts/promotion.py` | Bounded byte read/write/remove scoped to one acquired Run environment. |
| `LocalArtifactCatalog` | `src/fleet_rlm/artifacts/local_catalog.py` | Atomic local blob store; blob plus `.meta.json` written through tempfile + `os.replace` under a lock. |
| `ArtifactReader` | `src/fleet_rlm/artifacts/reader.py` | Authorized, checksum-verified reads of committed metadata and content. |
| `WorkspaceArtifactBlobGateway` | `src/fleet_rlm/artifacts/workspace_storage.py` | Reads artifact bytes from mounted Workspace Volume storage. |

## How it works

During a Run, the host `FileToolHost` in `src/fleet_rlm/files/tools.py` stages candidate bytes privately inside the Run scope and records an `ArtifactCandidate` per publication. `RunLifecycle.finish()` in `src/fleet_rlm/chat/run_lifecycle.py` owns promotion: `ArtifactPromotion.validate` checks the whole batch (ownership ids match the access/session/run, unique ids, unique and distinct staging/durable paths, size within the 10 MiB default cap, valid 64-hex checksum, paths free of `..`, backslashes, and NUL), then the lifecycle reads staged bytes back through the `RunArtifactSink`, verifies length and SHA-256, writes them to the durable path, and passes `PromotedArtifact` values into the atomic Turn commit. The commit writes the artifact metadata row and the committed `ArtifactPart` together, so publication and history advance in one transaction.

```mermaid
graph TD
    RUN[Run output bytes] --> CAND[ArtifactCandidate staging]
    CAND --> VAL[ArtifactPromotion.validate]
    VAL --> READ[verified-bytes readback<br/>sink read + sha256]
    READ --> WR[durable byte write<br/>tempfile + os.replace]
    WR --> COMMIT[Atomic Turn Commit<br/>RunLifecycle.finish]
    COMMIT --> PUB[public committed Artifact]
    PUB --> READER[ArtifactReader.content]
    READER --> CHECK[reverify size + sha256]
    CHECK --> OUT[download bytes]
    VAL -. rejected .-> RB[rollback written bytes]
```

`LocalArtifactCatalog` stores content as a `.bin` blob and a `.meta.json` record under UUID-unique names, written through a temporary-file plus `os.replace` sequence so a blob is never observed half-written. When a Volume filesystem is configured, the same bytes are mirrored to Workspace Volume Scope (`artifacts/{id}/blob` and `artifacts/{id}/meta.json`) and the run-scoped logical sandbox path `sessions/{sid}/runs/{rid}/artifacts/{id}.ext`. The record holds private fields (`storage_key`, `sandbox_path`, `volume_blob_path`) that never appear in the API.

Reads are integrity-checked twice. `ArtifactReader.content()` reauthorizes the requester, reads the blob through the `ArtifactBlobGateway`, and rejects the result if the byte length or SHA-256 does not match the committed metadata; a mismatch surfaces as `ArtifactNotFoundError`, so corrupted bytes are never a successful download. The routes set `ETag` to the quoted checksum and `X-Content-Type-Options: nosniff`.

Orphan-byte GC eligibility follows from the two-phase design. Durable bytes are written before the metadata commit; a crash between the byte write and the commit can leave orphan bytes, but never a public row, because an artifact row only exists with a committed Turn and only a committed Turn references durable paths. Such orphans are GC-eligible, swept best-effort by `cleanup_orphan_bytes` in `src/fleet_rlm/daytona/workspace_gateway.py`, launched as a deferred post-readiness task in `src/fleet_rlm/composition/daytona.py` so it never blocks startup.

## Integration points

- [Turn pipeline](turn-pipeline/index.md) — `RunLifecycle.finish()` owns candidate validation, verified-bytes promotion, rollback, and the atomic commit.
- [Sessions and history](systems--sessions-history) — the committed `ArtifactPart` carries `artifact_id`, kind, title, media type, size, and checksum inside the CommittedTurn.
- [Files and workspace](systems--files-workspace) — Volume path layout comes from `VolumePaths`; Attachments are the upload-time counterpart.
- [Artifacts and attachments primitives](primitives--artifacts-and-attachments) — shared domain-type view.
- [Artifacts publication feature](features--artifacts-publication) — the user-facing capability narrative.

## Entry points for modification

- Candidate validation or size policy: `src/fleet_rlm/artifacts/promotion.py` and `src/fleet_rlm/artifacts/safety.py`.
- Blob/catalog storage or Volume mirroring: `src/fleet_rlm/artifacts/local_catalog.py` and `src/fleet_rlm/artifacts/workspace_storage.py`.
- Read integrity or error mapping: `src/fleet_rlm/artifacts/reader.py` (a storage failure must stay `ArtifactStorageError`; never leak raw exceptions to clients).
- Staging during the Run: `src/fleet_rlm/files/tools.py` (`FileToolHost`).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/artifacts/models.py` | Candidate, ref, access, and content domain types. |
| `src/fleet_rlm/artifacts/promotion.py` | Complete-batch candidate validation policy. |
| `src/fleet_rlm/artifacts/local_catalog.py` | Atomic local blob store plus reader/blob adapters. |
| `src/fleet_rlm/artifacts/reader.py` | Authorized, integrity-checked artifact reads. |
| `src/fleet_rlm/artifacts/safety.py` | Kind, title, size, and content validation (10 MiB default cap). |
| `src/fleet_rlm/artifacts/workspace_storage.py` | Volume-backed artifact blob reads. |
