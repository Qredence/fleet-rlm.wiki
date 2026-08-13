# Artifacts publication
Active contributors: Zachary BENSALEM


Artifacts are the durable, published outputs of a Run. This page covers how a private Artifact Candidate becomes a committed Artifact, the atomic publication boundary, reads, and the TUI download validation. See [attachments](features--attachments) for input files and [workspace files](features--workspace-files) for Session Workspace state.

## Purpose

During a Turn the RLM may produce outputs worth keeping: reports, generated data, or other deliverables. Fleet separates the private, tentative output inside the Run from the public, committed Artifact. Publication is atomic and commit-gated: an Artifact only becomes visible if the Turn commits, and a failed commit leaves no public Artifact row.

## How it works

### Artifact Candidates

Inside a Run, the RLM (or a Tool) stages private bytes as an Artifact Candidate. A Candidate records an opaque id, its session and Run ownership, kind (`text`, `markdown`, or `json`), title, media type, byte size, SHA-256, a staging path, and a UUID-unique durable path. Candidates are private Run state until promotion.

### Promotion at commit

`RunLifecycle.finish()` promotes candidates only when the outcome succeeds:

1. **Validate.** `ArtifactPromotion.validate()` checks candidate ownership, unique ids and locations, that staging and durable paths differ, safe paths (no `..`, backslash, or NUL), a valid size within `max_artifact_bytes` (default 10485760), and a well-formed 64-hex SHA-256.
2. **Read and verify.** Candidate bytes are read from the Run's artifact sink and checked against the recorded size and checksum. A mismatch raises an integrity error and the Turn does not commit.
3. **Publish bytes.** Verified bytes are written to the UUID-unique durable path.
4. **Commit metadata atomically.** The Artifact metadata commits in the same transaction as the Turn Commit. This is the only publication boundary: before the commit the bytes are private staging; after the commit the Artifact is public.
5. **Clean up staging.** Staged candidates are removed after commit (or handed to the cleanup supervisor).

```mermaid
sequenceDiagram
    participant Run as RLMRunner/Tool
    participant L as RunLifecycle.finish()
    participant P as ArtifactPromotion
    participant Vol as Volume Scope
    participant DB as Turn/Artifact commit
    Run-->>L: ArtifactCandidates
    L->>P: validate(candidates)
    P-->>L: validated
    L->>Vol: read + verify candidate bytes
    L->>Vol: write to durable path
    L->>DB: commit Turn + artifact metadata
    DB-->>L: CommittedTurnReceipt
    L->>Vol: remove staging
    L-->>Run: artifacts in receipt
```

### Reads

- `GET /api/artifacts/{artifact_id}` returns the Artifact metadata.
- `GET /api/artifacts/{artifact_id}/content` returns the bytes with integrity headers: `ETag` set to the quoted SHA-256, `Content-Length`, `Content-Disposition`, and `X-Content-Type-Options: nosniff`.

### TUI download validation

The terminal client downloads an Artifact with `artifact <uuid> --output <path>`. `saveArtifact()` in `src/fleet-tui/src/cli-core.ts` reads the `content-length` and `ETag` headers, streams the body to a temporary `.part` file while hashing SHA-256, then verifies that the byte size and digest match before atomically renaming the temp file over the destination. Any mismatch discards the partial file.

## Failure semantics

- A failed metadata commit may leave GC-eligible orphan bytes, but never a public Artifact row.
- A failed `RunLifecycle.finish()` rolls back durable paths and staging in reverse order and settles the claim as failed.
- Artifact Candidate bytes are verified before any durable write, so a corrupted candidate fails the commit rather than publishing bad bytes.

## Integration points

- `src/fleet_rlm/chat/run_lifecycle.py` owns promotion, commit, and rollback.
- `src/fleet_rlm/artifacts/promotion.py` is `ArtifactPromotion` and the `RunArtifactSink` protocol.
- `src/fleet_rlm/api/routes/artifacts.py` owns the metadata and content routes.
- `src/fleet_rlm/tools/fleet-tui/src/cli-core.ts` owns the CLI download validation.

## Entry points for modification

- To change the artifact size cap, edit `max_artifact_bytes` in `src/fleet_rlm/config.py`.
- To change validation policy, edit `ArtifactPromotion` in `src/fleet_rlm/artifacts/promotion.py`.
- To change the artifact routes, edit `src/fleet_rlm/api/routes/artifacts.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/run_lifecycle.py` | Promotion, atomic commit, rollback |
| `src/fleet_rlm/artifacts/promotion.py` | Candidate validation and `RunArtifactSink` |
| `src/fleet_rlm/api/routes/artifacts.py` | Metadata and content endpoints |
| `src/fleet_rlm/artifacts/models.py` | `ArtifactCandidate`, `ArtifactRef` |
| `src/fleet_rlm/tools/fleet-tui/src/cli-core.ts` | TUI download verification |
