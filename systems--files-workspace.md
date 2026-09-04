# Files and workspace
Active contributors: Zachary BENSALEM, Zochory

## Purpose

This page covers `src/fleet_rlm/workspace/`: the Attachment upload lifecycle, the Session Workspace and Project tool surfaces, the public `files/` workspace access service, the pinned-address URL tool, and the shared path, validation, and storage contracts underneath them. All durable file state lives in Workspace Volume Scope along Fleet-controlled logical paths; Session Workspace and Project writes are immediately durable regardless of Turn outcome, while Artifact Candidates stay private until Turn Commit (see [Artifacts](systems--artifacts)).

## Directory layout

```
src/fleet_rlm/workspace/
├── __init__.py
├── errors.py                 # AttachmentError, AttachmentNotFoundError, AttachmentValidationError
├── host_volume.py            # HostVolumeMirror + host gateways for deterministic tests
├── lifecycle.py              # AttachmentLifecycleService: upload, authorize, stage
├── local_catalog.py          # Local attachment catalog + Volume blob gateway adapter
├── memory_models.py          # Workspace Memory values and store port
├── memory_tools.py           # Workspace Memory dspy.Tools
├── models.py                 # AttachmentRef, AttachmentUpload, StagedAttachment, PreparedAttachments
├── paths.py                  # Attachment storage and run-staging path policies
├── project_tools.py          # projects/<slug>/ tool surface
├── safety.py                 # filename and upload size validation
├── tools.py                  # FileToolHost: attachment read tools + Artifact Candidate staging
├── url_tool.py               # public-URL fetch tool with pinned address validation
├── volume_paths.py           # VolumePaths layout, mount/slug/id validation
├── volume_storage.py         # WorkspaceVolumeGateway protocols
├── workspace_access.py       # public files/ WorkspaceFileService
├── workspace_models.py       # SessionWorkspaceFS port, WorkspaceEntry, WorkspaceConflictError
├── workspace_tools.py        # Session Workspace dspy.Tools
└── workspace_validation.py   # lexical Session Workspace path policy
```

(The memory candidate modules `memory_candidates.py` and `memory_candidate_tools.py` are covered by [Memory candidates](features--memory-candidates).)

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `AttachmentLifecycleService` | `src/fleet_rlm/attachments/lifecycle.py` | Owns upload, authorization, integrity, and Run staging of attachments. |
| `AttachmentRef` | `src/fleet_rlm/workspace/models.py` | Safe upload metadata: id, filename, content type, size, checksum; no storage refs. |
| `VolumePaths` | `src/fleet_rlm/workspace/paths.py` | Validated logical layout under the mount (default `/home/daytona/fleet`). |
| `SessionWorkspaceFS` (Protocol) | `src/fleet_rlm/workspace/models.py` | Sync workspace port: list/stat/paged-read/write/append/delete/patch. |
| `WorkspaceToolHost` | `src/fleet_rlm/workspace/workspace.py` | Binds one Session Workspace to synchronous `dspy.Tool` objects. |
| `ProjectToolHost` | `src/fleet_rlm/workspace/projects.py` | Same machinery rooted at the `projects/` Volume root. |
| `WorkspaceFileService` | `src/fleet_rlm/workspace/workspace.py` | Public `files/` namespace service; clients never supply provider ids. |
| `UrlToolHost` | `src/fleet_rlm/workspace/url.py` | Bounded public-text URL retrieval behind the host boundary. |
| `HostVolumeMirror` | `src/fleet_rlm/workspace/storage.py` | Host-backed Volume adapter for deterministic local tests. |

## How it works

Volume layout is centralized in `VolumePaths` (`src/fleet_rlm/workspace/paths.py`). Path tokens must be UUID-shaped (`validate_path_id`); Project slugs must match `^[a-z0-9][a-z0-9._-]{0,63}$` and can never shadow the reserved Volume roots `sessions`, `files`, `artifacts`, `attachments`, or `memory`. Mount paths are absolute, non-root, and excluded from prohibited system prefixes.

Attachments flow through `AttachmentLifecycleService` in `src/fleet_rlm/attachments/lifecycle.py`: the upload route hands an `AttachmentUpload` (streaming `AsyncByteSource`), the service sanitizes the filename, enforces the byte cap in `src/fleet_rlm/attachments/safety.py`, computes the SHA-256, writes bytes through a blob gateway, and records the catalog row. At Turn preparation, selected attachments are reauthorized and staged into run-scoped logical paths through an `AttachmentRun` sink. The RLM then reads them through the tools in `src/fleet_rlm/attachments/tools.py`, which reauthorize every call.

Session Workspace tools (`WorkspaceToolHost` in `src/fleet_rlm/workspace/workspace.py`) and Project tools (`src/fleet_rlm/workspace/projects.py`) are synchronous DSPy tools bound to one authorized filesystem. They support: `list_workspace_files` (bounded 100-entry pages), `stat_workspace_file`, `read_workspace_text` (cursor-paged, max 10,000 chars), `write_workspace_text` (with `overwrite`), `append_workspace_text`, `delete_workspace_path`, and `edit_workspace_text`; projects expose the matching `delete_project_path`/`edit_project_text` pair plus list/read/write/append. Workspace path lexis is strict (`src/fleet_rlm/workspace/paths.py`): relative only, canonical, max depth 8, max 1,024 bytes, `.fleet` reserved.

```mermaid
graph TD
    UP[upload route] --> LS[AttachmentLifecycleService]
    LS --> VG[Volume gateway / HostVolume]
    VG --> VOL[(Workspace Volume)]
    PREP[Turn preparation] --> STAGE[run-scoped staging]
    STAGE --> FTH[FileToolHost dspy.Tools]
    PREP --> WS[DaytonaSessionWorkspaceFS]
    WS --> WTH[WorkspaceToolHost tools]
    WS --> PJT[ProjectToolHost tools]
    WS --> MEM[Workspace Memory tools<br/>memory_tools.py]
    WTH --> AG[Workspace agent<br/>mount + locks + inode revalidate]
    AG --> VOL
```

Writes and appends close the cross-Sandbox TOCTOU window: the optional `expected_sha256` precondition is compared and the mutation applied inside a single mounted Workspace agent operation (in `src/fleet_rlm/daytona/workspace_agent/runtime.py`) with target locks plus inode revalidation; there is no separate host read in between. Errors map to stable codes: `checksum_mismatch`, `not_empty`, `ambiguous`, `missing`, each surfaced as a `conflict` tool error. Symlinks, FIFOs, and other non-regular nodes fail closed.

WS-7 deviation. The former append/update-only "no delete tool" invariant was ended by a user-approved WS-7 deviation (see `AGENTS.md`). `delete_workspace_path` and `edit_workspace_text` now mutate the same scope under strict semantics: delete targets regular files and EMPTY directories only; it never recurses and never follows symlinks; conditional preconditions use `expected_sha256`. No tool ever deletes or edits Attachments or Artifacts.

The URL tool (`src/fleet_rlm/workspace/url.py`) fetches public text behind the host boundary: https-equivalent public URLs only, at most 3 redirects, 10 s timeout, 64 KiB chunks, a fixed allowlist of media types, and pinned address validation. The hostname is resolved at validate time and the request pins the resolved address, rejecting private, loopback, link-local, and multicast ranges via `ipaddress`, so DNS rebinding between validation and connect is closed. Fetched text is stored under `sources/urls/` in Session Workspace (or a bounded process-local cache where durable storage is unavailable).

`HostVolumeMirror` (`src/fleet_rlm/workspace/storage.py`) maps logical Volume paths to one isolated host directory for deterministic tests; it validates that every logical path stays under the mount and skips symlinks during enumeration. `WorkspaceFileService` (`src/fleet_rlm/workspace/workspace.py`) exposes independent read/write access to the public `files/` namespace to the Fleet API, with the same checksum-preconditioned mutations.

## Integration points

- [Volumes and workspace](daytona-runtime/volumes-and-workspace.md) — the Daytona mounting machinery and Workspace agent runtime backing `SessionWorkspaceFS`.
- [Workspace memory](systems--workspace-memory) — `memory_tools.py` and `memory_models.py` in detail.
- [Artifacts](systems--artifacts) — Candidate staging in `FileToolHost` and promotion at Turn Commit.
- [Turn pipeline](turn-pipeline/index.md) — preparation binds these tools into the `RLMExecutionSpec`.
- [Workspace files feature](features--workspace-files) and [Attachments feature](features--attachments) — user-facing capability narratives.

## Entry points for modification

- Tool surface or error taxonomy: `src/fleet_rlm/workspace/workspace.py`, `src/fleet_rlm/workspace/projects.py`, `src/fleet_rlm/workspace/models.py`.
- Path policy: `src/fleet_rlm/workspace/paths.py`, `src/fleet_rlm/workspace/paths.py`.
- Upload validation and limits: `src/fleet_rlm/attachments/safety.py`, `src/fleet_rlm/attachments/lifecycle.py`.
- URL policy (media types, timeouts, address pinning): `src/fleet_rlm/workspace/url.py`.
- Deterministic local storage: `src/fleet_rlm/workspace/storage.py`, `src/fleet_rlm/attachments/local_catalog.py`, `src/fleet_rlm/workspace/paths.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/attachments/lifecycle.py` | Attachment upload/authorize/stage policy. |
| `src/fleet_rlm/attachments/tools.py` | RLM-facing attachment read tools. |
| `src/fleet_rlm/artifacts/tools.py` | RLM-facing Artifact Candidate staging tools. |
| `src/fleet_rlm/workspace/workspace.py` | Session Workspace list/stat/read/write/append/edit/delete tools. |
| `src/fleet_rlm/workspace/projects.py` | Project deliverable tools on the projects root. |
| `src/fleet_rlm/workspace/url.py` | Public-URL tool with pinned address validation. |
| `src/fleet_rlm/workspace/paths.py` | Volume layout and id/slug/mount validation. |
| `src/fleet_rlm/workspace/workspace.py` | Public files/ namespace service. |
| `src/fleet_rlm/workspace/paths.py` | Lexical workspace path policy. |
