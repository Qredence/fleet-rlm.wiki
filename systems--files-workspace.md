# Files and workspace
Active contributors: Zachary BENSALEM


## Purpose

This page covers the durable file surfaces in `src/fleet_rlm/files/`: Attachment upload and staging, the Session Workspace tools, the Project deliverable tools, the public `files/` REST namespace, the bounded public URL tool, and the safe Volume path layout they share. These are the only ways a Run persists files that survive the sandbox. Writes are immediate private state independent of Turn Commit; they never become public Artifacts by themselves.

## Directory layout

```
src/fleet_rlm/files/
├── __init__.py
├── errors.py
├── host_volume.py              # host-backed Volume mirror for tests
├── lifecycle.py                # AttachmentLifecycleService
├── local_catalog.py            # attachment catalog values
├── memory_candidate_tools.py   # propose_memory tool (Root-only)
├── memory_candidates.py        # Run-scoped memory candidate promotion
├── memory_models.py            # Workspace Memory record values (shared)
├── memory_tools.py             # Workspace Memory tool host (shared)
├── models.py                   # attachment access/upload/ref values
├── paths.py                    # attachment path policies
├── project_tools.py            # ProjectToolHost
├── safety.py                   # filename/upload-size sanitization
├── tools.py                    # Session Workspace tool host (attachment + misc tools)
├── url_tool.py                 # bounded public-text URL tool
├── volume_paths.py             # VolumePaths layout and path guards
├── volume_storage.py           # Workspace Volume blob gateway
├── workspace_access.py         # WorkspaceFileService (public files/ namespace)
├── workspace_models.py         # SessionWorkspaceFS protocol + capability metadata
├── workspace_tools.py          # WorkspaceToolHost
└── workspace_validation.py     # normalize_workspace_path
```

Routes live in `src/fleet_rlm/api/routes/attachments.py`, `src/fleet_rlm/api/routes/workspace_files.py`, and `src/fleet_rlm/api/routes/volume.py`. Workspace Memory tooling lives here too and is covered on the [Workspace memory](systems--workspace-memory) page.

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `AttachmentLifecycleService` | `src/fleet_rlm/files/lifecycle.py` | Owns upload, authorization, integrity, and Run staging for Attachments. |
| `AttachmentCatalog` / `AttachmentBlobGateway` | `src/fleet_rlm/files/lifecycle.py` | Ports for attachment metadata and byte storage. |
| `WorkspaceToolHost` | `src/fleet_rlm/files/workspace_tools.py` | Binds seven Session Workspace tools to one authorized workspace. |
| `ProjectToolHost` | `src/fleet_rlm/files/project_tools.py` | Binds six Project tools under `projects/<slug>/`. |
| `SessionWorkspaceFS` | `src/fleet_rlm/files/workspace_models.py` | Protocol for list/stat/read/write/append/delete/patch operations. |
| `WorkspaceCapabilityMetadata` | `src/fleet_rlm/files/workspace_models.py` | Tells the model whether durable workspace tools are available. |
| `WorkspaceFileService` | `src/fleet_rlm/files/workspace_access.py` | Deep public `files/` boundary over the Workspace Volume. |
| `VolumePaths` | `src/fleet_rlm/files/volume_paths.py` | Validated logical layout for all Fleet-managed Volume roots. |
| `normalize_workspace_path` | `src/fleet_rlm/files/workspace_validation.py` | Lexical policy for canonical POSIX-relative workspace paths. |
| `UrlToolHost` (in `url_tool.py`) | `src/fleet_rlm/files/url_tool.py` | Bounded public-text URL retrieval kept behind the host boundary. |

## How it works

Uploads go through `AttachmentLifecycleService.upload`: it streams the source in bounded chunks, sanitizes the filename, computes a SHA-256, writes the blob to the Volume, and only then creates catalog metadata. `prepare_run` verifies each selected attachment's size and checksum against its ref, stages the bytes into the Run, and rolls back any written staging on failure. A Turn selects up to 32 attachments.

```mermaid
flowchart TD
    U[Upload] --> LC[AttachmentLifecycleService.upload]
    LC --> BLOB[write blob to Volume]
    BLOB --> META[create catalog metadata]
    META --> PREP[prepare_run integrity check + stage]
    PREP --> RUN[Run execution]
    RUN --> WT[WorkspaceToolHost tools]
    WT --> WS[sessions/{sid}/workspace]
    RUN --> PT[ProjectToolHost tools]
    PT --> PJ[projects/{slug}]
    RUN --> UT[UrlToolHost fetch_url]
    UT --> URL[sources/urls in workspace]
```

The Session Workspace tools in `src/fleet_rlm/files/workspace_tools.py` are `list_workspace_files`, `stat_workspace_file`, `read_workspace_text`, `write_workspace_text`, `append_workspace_text`, `delete_workspace_path`, and `edit_workspace_text`. Reads are paged with an opaque `next_cursor` until `eof` (max 10,000 chars per page). Writes honor an `overwrite` flag. The WS-7 deviation ended the old no-delete invariant: `delete_workspace_path` removes regular files and EMPTY directories only, never recurses, never follows symlinks, and rejects FIFOs and other non-regular nodes. `edit_workspace_text` replaces exactly one unique occurrence of `old` with `new`; it fails when `old` is absent or ambiguous. Both delete and edit accept an optional `expected_sha256` precondition so a changed file fails the mutation rather than being clobbered. Write and append enforce the workspace size bound. Tool event views expose only bounded metadata, never file content or edit fragments.

Project tools in `src/fleet_rlm/files/project_tools.py` mirror the workspace tools but target `projects/<slug>/`, where the model names the slug explicitly and the backend only sanitizes it against `^[a-z0-9][a-z0-9._-]{0,63}$`. Reserved Volume roots (`sessions`, `files`, `artifacts`, `attachments`, `memory`) cannot be slugs. `delete_project_path` and `edit_project_text` carry the same file-and-empty-directory and `expected_sha256` semantics. Project writes are immediate private state for durable deliverables; scratch belongs in the Session Workspace.

The public REST boundary is `src/fleet_rlm/files/workspace_access.py`. `WorkspaceFileService` exposes list/stat/read/write/append/delete/patch over the public `files/` root of the Workspace Volume, mounted through a `WorkspaceAccessGateway`. The host adapter `_HostWorkspaceFileSession` is a credential-free local substitute for deterministic tests and rejects every symlink component.

Path safety is centralized in `src/fleet_rlm/files/workspace_validation.py` (canonical relative paths, max depth 8, no traversal, reserved `.fleet` component) and `src/fleet_rlm/files/volume_paths.py` (UUID-shaped path ids, project slugs, mount validation against prohibited system directories, and `resolve_under_root`). The URL tool in `src/fleet_rlm/files/url_tool.py` is bounded (3 redirects, 10 s timeout, allowlisted media types, workspace `sources/urls` cache) and has no ambient proxy.

## Integration points

- **Volume layout**: every surface above reads paths from `src/fleet_rlm/files/volume_paths.py`; the read-only `GET /api/volume/tree` route in `src/fleet_rlm/api/routes/volume.py` exposes a bounded logical view.
- **Skills**: workspace and project tools are installed per-Turn and documented for the model by the `workspace-files` and `report-builder` Skills; see [Skills](systems--skills).
- **Artifacts**: `publish_workspace_artifact` promotes validated workspace bytes into a private Artifact Candidate; see [Artifacts](systems--artifacts).
- **Session durability**: Session Workspace files live under `sessions/{session_id}/workspace/` and survive failed Runs and sandbox replacement independently of Turn Commit; see [Sessions and history](systems--sessions-history).

## Entry points for modification

- Add or change Session Workspace tool semantics in `src/fleet_rlm/files/workspace_tools.py` and the `SessionWorkspaceFS` protocol in `src/fleet_rlm/files/workspace_models.py`.
- Change Project tool semantics or slug rules in `src/fleet_rlm/files/project_tools.py` and `src/fleet_rlm/files/volume_paths.py`.
- Change the public `files/` REST surface in `src/fleet_rlm/files/workspace_access.py` and `src/fleet_rlm/api/routes/workspace_files.py`.
- Change Attachment upload/staging in `src/fleet_rlm/files/lifecycle.py` and `src/fleet_rlm/api/routes/attachments.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/files/lifecycle.py` | `AttachmentLifecycleService` upload, authorization, and Run staging. |
| `src/fleet_rlm/files/workspace_tools.py` | `WorkspaceToolHost` Session Workspace tools. |
| `src/fleet_rlm/files/project_tools.py` | `ProjectToolHost` Project deliverable tools. |
| `src/fleet_rlm/files/workspace_models.py` | `SessionWorkspaceFS` protocol and capability metadata. |
| `src/fleet_rlm/files/workspace_access.py` | `WorkspaceFileService` public `files/` namespace. |
| `src/fleet_rlm/files/volume_paths.py` | `VolumePaths` layout and path guards. |
| `src/fleet_rlm/files/workspace_validation.py` | Workspace path lexical policy. |
| `src/fleet_rlm/files/url_tool.py` | Bounded public-text URL tool. |
| `src/fleet_rlm/files/host_volume.py` | Host-backed Volume mirror for deterministic tests. |
