# Artifacts

Artifacts are durable, checksum-verified publications of Run output. A Run may stage private `ArtifactCandidate` values, but only the atomic Turn Commit promotes them into committed `Artifact` records that API clients can read.

## Purpose

- Validate kind, title, size, and content shape for publishable output (text, markdown, JSON).
- Hold private staging bytes during a Run and gate all durability on Turn Commit.
- Serve authorized, integrity-checked reads without exposing storage topology.

## Key abstractions

| Abstraction | Role | Source |
| --- | --- | --- |
| `ArtifactRef` | Public metadata: id, session, run, kind, title, media type, byte size, SHA-256 checksum; no host paths | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/models.py` |
| `ArtifactCandidate` | Private run-scoped record with staging and durable paths; visible only inside the host | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/models.py` |
| `ArtifactPromotion` | Pure policy that validates one complete candidate batch (ownership, unique ids and paths, size, checksum, safe paths) before any durable write | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/promotion.py` |
| Safety helpers | `parse_kind`, `sanitize_title`, `validate_content_size` (default 10 MiB cap), `encode_content` (JSON kind must parse) | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/safety.py` |
| `ArtifactReader` | Reads catalog metadata plus blob bytes and re-verifies size and checksum on every read | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/reader.py` |
| `ArtifactCatalog` / `ArtifactBlobGateway` protocols | Storage seams; `local_catalog.py` and `workspace_storage.py` bind them to the database and Workspace Volume Scope | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/reader.py` |

## How it works

During a Daytona Run, the host writes candidate bytes to private staging paths in the mounted Workspace Volume. `FileToolHost` (in `files/tools.py`) collects `ArtifactCandidate` values as the model publishes. Nothing becomes durable yet.

```mermaid
sequenceDiagram
    participant Run as Run (Daytona)
    participant FH as FileToolHost
    participant AP as ArtifactPromotion
    participant TL as TurnLifecycle.finish
    Run->>FH: publish artifact content
    FH->>FH: stage bytes privately, build ArtifactCandidate
    FH->>AP: validate(candidate batch, access, session_id, run_id)
    AP-->>FH: validated candidates
    FH->>TL: hand candidates into commit
    TL->>TL: atomic commit: move staged bytes to durable paths + record ArtifactRef
    Note over TL: failed Turn: staged bytes stay private, promotion never runs
```

`ArtifactPromotion.validate` rejects candidates whose user, Workspace, Session, or Run does not match the Turn authority, and any duplicate id or path. `ArtifactReader.content` re-reads committed bytes through the blob gateway and treats any size or checksum mismatch as `ArtifactNotFoundError`, so corrupted storage reads as absence rather than bad data. Errors stay closed: storage failures surface as `ArtifactStorageError` without provider detail.

## Integration points

- HTTP routes return `ArtifactRef` metadata and content; see [REST endpoints](api--rest-endpoints).
- Committed artifacts appear in replay as validated `ArtifactPart` values in `sessions/committed_turn.py`; see [Sessions and history](systems--sessions-history) and [Turn commit and replay](turn-pipeline/index.md).
- Durability depends on Workspace Volume Scope backends implemented by the Daytona runtime; see [Daytona runtime](daytona-runtime/index.md).
- The operator-facing flow is described in [Artifacts publication](features--artifacts-publication).

## Entry points for modification

- New accepted kind: extend `ArtifactKind`, `KIND_MEDIA_TYPES`, `KIND_EXTENSIONS` in `models.py` and the encoder rules in `safety.py`; this changes the public contract and committed `ArtifactPart` validation.
- Size policy: tune `DEFAULT_MAX_BYTES` in `safety.py` and the `max_artifact_bytes` wiring in `files/tools.py`.
- Storage backend: implement `ArtifactCatalog` and `ArtifactBlobGateway`; `WorkspaceArtifactBlobGateway` in `workspace_storage.py` shows the volume-backed binding.

## Key source files

| File | Contents |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/models.py` | `ArtifactRef`, `ArtifactCandidate`, `ArtifactContent`, `ArtifactAccess`, kind tables |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/promotion.py` | `ArtifactPromotion` batch validation and `RunArtifactSink` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/reader.py` | `ArtifactReader`, `StoredArtifact`, read protocols |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/safety.py` | Kind, title, size, and content validation |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/local_catalog.py` | Catalog implementation |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/workspace_storage.py` | Volume-backed blob gateway |

## Related pages

- [Sessions and history](systems--sessions-history)
- [Daytona runtime](daytona-runtime/index.md)
- [Glossary](overview--glossary)
