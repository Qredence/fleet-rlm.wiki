# Artifact publication

Artifacts are the durable, verified outputs of a Turn: text, markdown, or JSON files the RLM declares during a Daytona Run. They move from private Candidates to committed resources only inside the atomic Turn Commit, and downloads are integrity-checked. Internals live in [Artifacts internals](systems--artifacts).

## Candidate to committed lifecycle

During a Run the RLM publishes output through the `create_artifact` host tool (or direct Session Workspace publication), which stages bytes privately and records an `ArtifactCandidate` (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/artifacts/promotion.py`, `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/tools.py`). At `TurnLifecycle.finish()`, the backend validates the whole candidate batch (ownership, unique locations, size within the 10 MiB `max_artifact_bytes` default, SHA-256 checksum format), re-reads each staged file and verifies its bytes against the declared size and checksum, then writes durable copies and commits them with the Turn atomically (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_lifecycle.py`).

A failed Turn rolls back staging and commits nothing: no Artifact is published. On success the stream emits `artifact.created` events before the single `run.completed`, so operators see the resources exactly when they become durable.

## Verification and download integrity

Each Artifact carries `byte_size` and `checksum_sha256` metadata, retrievable through `GET /api/artifacts/{id}` and downloaded via `GET /api/artifacts/{id}/content` (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/artifacts.py`). The download response sets a sanitized filename by kind (`.txt`, `.md`, `.json`), an `ETag` equal to the SHA-256 checksum, and `X-Content-Type-Options: nosniff`. The CLI and TUI download paths verify both content length and SHA-256 against that metadata before accepting a file.

## Daytona-only gating

Publication requires a Run Artifact sink, which only the Daytona Run Environment provides. In the Deno Runtime there is no sink and the workspace/artifact surface is advertised as unavailable; a `create_artifact` attempt surfaces a public error rather than a promoted Artifact. Deno Runs can still read Attachments and produce text answers; they simply have no durable output channel. See [Turn execution](features--turn-execution) for the shared streamed-evidence path.

## Related pages

- [Artifacts internals](systems--artifacts)
- [Turn execution](features--turn-execution)
- [REST endpoints](api--rest-endpoints)
- [Workspace files and memory](features--workspace-files-memory)
