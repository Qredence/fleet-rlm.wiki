# Artifacts and attachments
Active contributors: Zachary BENSALEM, Zochory


## Purpose

This page catalogs the byte-bearing domain objects: uploaded Attachments,
private Artifact Candidates promoted at Turn Commit, the logical Volume path
layout they live under, and Workspace Memory records (treated at this level as
workspace state, not session content). Storage, promotion, and tool flows are
in [artifacts](systems--artifacts), [files and workspace](systems--files-workspace),
and [workspace memory](systems--workspace-memory).

## Key abstractions

| Type | File | Description |
|------|------|-------------|
| `AttachmentAccess` | `src/fleet_rlm/workspace/models.py` | Tenant authority `(user_id, workspace_id)` for attachment operations. |
| `AttachmentUpload` / `AsyncByteSource` | `src/fleet_rlm/workspace/models.py` | Streaming upload input: filename, optional content type, async byte reader. |
| `AttachmentRef` | `src/fleet_rlm/workspace/models.py` | Safe public metadata: `id`, `filename`, `content_type`, `byte_size`, `checksum_sha256`. No host or sandbox paths. |
| `StagedAttachment` | `src/fleet_rlm/workspace/models.py` | Fleet-controlled logical sandbox path for one staged attachment, e.g. `sessions/{sid}/runs/{rid}/attachments/{id}/`. |
| `PreparedAttachment` / `PreparedAttachments` | `src/fleet_rlm/workspace/models.py` | Authorized, integrity-checked metadata ready for one Run, plus staged paths. |
| `RunAttachmentSink` (Protocol) | `src/fleet_rlm/workspace/models.py` | `write_private` / `remove_private` port used during preparation. |
| `ArtifactKind` | `src/fleet_rlm/artifacts/models.py` | Closed kind set `text` / `markdown` / `json` with fixed media types (`text/plain`, `text/markdown`, `application/json`) and extensions. |
| `ArtifactCandidate` | `src/fleet_rlm/artifacts/models.py` | Private Run output that becomes an Artifact only through Turn Commit: identity + `staging_path` + `durable_path`, both Fleet-internal. |
| `ArtifactRef` | `src/fleet_rlm/artifacts/models.py` | Public metadata after promotion: `id`, `session_id`, `run_id`, `kind`, `title`, `media_type`, `byte_size`, `checksum_sha256`. |
| `ArtifactContent` | `src/fleet_rlm/artifacts/models.py` | `ArtifactRef` plus the verified bytes. |
| `CompletedRun` | `src/fleet_rlm/artifacts/models.py` | Run identity whose private `result.json` snapshot may remain; not an Artifact. |
| `VolumePaths` | `src/fleet_rlm/workspace/paths.py` | Deep facade over the logical volume layout under one validated mount (`/home/daytona/fleet` by default). |
| `validate_mount_path` / `validate_path_id` / `validate_project_slug` / `resolve_under_root` | `src/fleet_rlm/workspace/paths.py` | Reject relative mounts, prohibited system prefixes (`/proc`, `/sys`, …), non-UUID ids, traversal, and reserved project slugs (`sessions`, `files`, `artifacts`, `attachments`, `memory`). |

## Verified bytes and checksums

Integrity is part of the type, not a side channel. `AttachmentRef`,
`PreparedAttachment`, `ArtifactCandidate`, `ArtifactRef`, and the durable
`ArtifactPart` in `src/fleet_rlm/sessions/committed_turn.py` all carry
`checksum_sha256` (exactly 64 lowercase hex digits) plus `byte_size`.
Write/append workspace mutations accept optional `expected_sha256`
preconditions, and compare-and-mutate happens inside one mounted Workspace
Agent operation so no cross-sandbox TOCTOU window opens.

## Volume paths

All location types are `PurePosixPath` logical paths on the shared Workspace
Volume, never host paths. `VolumePaths` fixes the layout:

| Root | Path | Contents |
|------|------|----------|
| Attachments | `attachments/{attachment_id}/blob` | Durable uploaded bytes |
| Artifacts | `artifacts/{artifact_id}/blob` + `meta.json` | Promoted public artifacts |
| Session workspace | `sessions/{session_id}/workspace/` | Immediate private session files |
| Run state | `sessions/{sid}/runs/{rid}/` | Per-run artifacts, staged attachments, private `result.json` |
| Public files | `files/` | Independent user workspace files, isolated from Fleet-managed roots |
| Projects | `projects/<slug>/` | Agent-named durable deliverable roots |
| Memory | `memory/MEMORIES.md` | Canonical Workspace Memory log |

## Workspace memory records

The upper-level shapes live in `src/fleet_rlm/workspace/models.py`. Storage
is one human-browsable volume file, `memory/MEMORIES.md`, with an optional
`# Fleet Memory v2` header and line-per-record entries in v1, v2, or
provenance-aware v3 (fixed-order `id` / `source` / `updated` metadata, optional
`supersedes`). Every listed row has one stable 8-hex-digit id; duplicate ids
fail closed. Budgets are constants: 256 KiB whole-file
(`WORKSPACE_MEMORY_BYTE_BUDGET`), 4 KiB per record
(`WORKSPACE_MEMORY_MAX_RECORD_BYTES`), and a 4 KiB per-Turn injection tail
(`WORKSPACE_MEMORY_INJECTION_TAIL_BYTES`). Like workspace files, memory appends
are immediate state that survive failed Runs and sandbox replacement
independent of Turn Commit.

## Integration points

- Candidates become durable artifacts only inside `RunLifecycle.finish()`'s
  atomic Turn Commit (see [turn pipeline](systems--turn-pipeline)).
- Staged and promoted records project into events: `attachment.read`,
  `artifact.created` (see [runtime events](primitives--runtime-events)) and the durable
  `AttachmentPart` / `ArtifactPart` in
  [sessions and turns](primitives--sessions-and-turns).

## Entry points for modification

- New artifact kind: extend `ArtifactKind`, `KIND_MEDIA_TYPES`, and
  `KIND_EXTENSIONS` in `src/fleet_rlm/artifacts/models.py`, plus the
  `ArtifactAssistantPart` kind Literal in `src/fleet_rlm/sessions/assistant_parts.py`.
- New volume root: add a resolver to `VolumePaths` in
  `src/fleet_rlm/workspace/paths.py`; keep it behind `resolve_under_root`
  and update `_RESERVED_PROJECT_SLUGS` if user-visible.
- Upload/artifact byte caps: `[defaults.storage]` in `config/fleet.toml`
  (10 MiB each).

## Key source files

| File | Role |
|------|------|
| `src/fleet_rlm/workspace/models.py` | Attachment value types and ports |
| `src/fleet_rlm/artifacts/models.py` | Artifact candidate/ref value types |
| `src/fleet_rlm/workspace/paths.py` | Safe logical volume layout |
| `src/fleet_rlm/workspace/models.py` | Workspace Memory record shapes and budgets |
