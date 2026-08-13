# Workspace files
Active contributors: Zachary BENSALEM


The Session Workspace is durable private file state that survives failed Runs and sandbox replacement. Project tools expose a browsable durable deliverables root under `projects/<slug>/`. This page covers both from the user's perspective: list, read, write, append, delete, and edit, plus checksum preconditions and delete/edit semantics. See [attachments](features--attachments) for Run input files, [artifacts publication](features--artifacts-publication) for committed outputs, and [workspace memory](features--workspace-memory) for the memory log.

## Purpose

A Turn runs inside a Daytona sandbox whose filesystem does not survive sandbox replacement, and Python globals do not survive either. The Session Workspace gives the RLM durable files under `sessions/{session_id}/workspace/` that do survive: the model can accumulate notes, intermediate results, and working documents across the Run and across sandbox replacement. Project files are durable deliverables under `projects/<slug>/` meant to stay browsable across Sessions. These writes are immediate and independent of Turn Commit.

## How it works

Daytona registers a set of Workspace Tools bound to one Session Workspace, and a parallel set of Project Tools bound to the projects root. Both share the same `SessionWorkspaceFS` machinery, so writes are atomic and immediately durable.

### Workspace Tools

- `list_workspace_files`: list immediate entries (path, limit 1..100, cursor).
- `stat_workspace_file`: bounded metadata for one path.
- `read_workspace_text`: read one UTF-8 page (`max_chars` in 1..10000), continuing with `next_cursor` until `eof`.
- `write_workspace_text`: write one UTF-8 file (`overwrite` flag, `expected_sha256` precondition on the REST surface).
- `append_workspace_text`: append UTF-8 text.
- `delete_workspace_path`: delete one file or one empty directory.
- `edit_workspace_text`: replace exactly one unique occurrence of `old` with `new`.

### Project Tools

The Project Tools mirror the Workspace set (`list_project_files`, `stat_project_file`, `read_project_text`, `write_project_text`, `delete_project_path`, `edit_project_text`) but operate on paths rooted at `projects/<slug>/`. The slug names the project and the backend sanitizes it; paths cannot target the projects root itself.

### Checksum preconditions

Write, append, delete, and edit accept an optional `expected_sha256`. When supplied, the mutation only proceeds if the current file content matches the expected checksum. This guards against overwriting or deleting content that changed since the model last read it. For write and append, the checksum comparison and the mutation happen inside one mounted Workspace agent operation with target locking and inode revalidation, so there is no cross-sandbox time-of-check/time-of-use window.

```mermaid
flowchart LR
    A[RLM in sandbox] --> B{Workspace or Project?}
    B -->|sessions/{id}/workspace| C[Workspace Tools]
    B -->|projects/slug| D[Project Tools]
    C --> E[SessionWorkspaceFS]
    D --> E
    E --> F[Volume Scope / durable mount]
    E --> G[atomic os.replace publish]
    E --> H[non-atomic overwrite fallback]
```

### Delete and edit semantics

- Delete targets regular files and EMPTY directories only. It never recurses and never follows symlinks. Non-empty directories, FIFOs, and other non-regular nodes fail closed.
- Edit replaces exactly one unique occurrence of `old`; it fails if the text is absent or appears more than once, or if the checksum precondition does not match.
- Publication uses an atomic `os.replace` where the volume backend supports it. Backends that reject atomic replace fall back to a non-atomic overwrite that keeps the new content if only the file `fsync` fails.

## The REST surface

The same capability is exposed over HTTP under `src/fleet_rlm/api/routes/workspace_files.py`:

- `GET /api/files`: list entries.
- `GET /api/files/stat?path=...`: stat one path.
- `GET /api/files/content?path=...`: read a page (bounded by `MAX_PUBLIC_READ_CHARS`, 10000).
- `PUT /api/files/content`: write.
- `POST /api/files/append`: append.
- `DELETE /api/files/content`: delete (mirrors the delete Tool semantics).
- `PATCH /api/files/content`: patch one unique occurrence.

Public errors map to closed HTTP responses (409 conflict for precondition mismatch, 404 not found, 400 invalid, 503 unavailable).

## Integration points

- `src/fleet_rlm/files/workspace_tools.py` binds the Workspace Tools and their event views.
- `src/fleet_rlm/files/project_tools.py` binds the Project Tools.
- `src/fleet_rlm/files/workspace_models.py` is `SessionWorkspaceFS`.
- `src/fleet_rlm/api/routes/workspace_files.py` is the REST surface.
- `src/fleet_rlm/files/workspace_access.py` is the public file service and bounds.

## Entry points for modification

- To change the read page bound, edit `MAX_PUBLIC_READ_CHARS` in `src/fleet_rlm/files/workspace_access.py`.
- To change the list page bound, edit `MAX_PUBLIC_LIST_LIMIT` in `src/fleet_rlm/files/workspace_access.py`.
- To change delete/edit semantics, edit `SessionWorkspaceFS` in `src/fleet_rlm/files/workspace_models.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/files/workspace_tools.py` | Session Workspace dspy.Tools and event views |
| `src/fleet_rlm/files/project_tools.py` | Project deliverables dspy.Tools and event views |
| `src/fleet_rlm/files/workspace_models.py` | `SessionWorkspaceFS` filesystem semantics |
| `src/fleet_rlm/api/routes/workspace_files.py` | REST surface for workspace files |
| `src/fleet_rlm/files/workspace_access.py` | Public file service, list/read bounds |
