# Workspace file workflows
Active contributors: Zachary BENSALEM

Use the Session Workspace for durable scratch, intermediate output, and
reports that must survive a failed Run. Use a Project for a named deliverable
that should remain browsable across Sessions. Use an Artifact when the output
is ready for commit-gated publication and download.

## Session Workspace

Session Workspace Tools operate under
`sessions/{session_id}/workspace/`. They are immediate writes: a failed or
cancelled Turn does not roll them back, and replacing the Daytona Sandbox does
not remove them. Available Tools are:

```text
list_workspace_files
stat_workspace_file
read_workspace_text
write_workspace_text
append_workspace_text
delete_workspace_path
edit_workspace_text
```

Read large files page by page, continuing with `next_cursor` until `eof`.
`write_workspace_text(..., overwrite=True)` replaces a file; append is useful
for incremental reports. `edit_workspace_text` requires exactly one unique
`old` fragment. Delete removes only one regular file or one empty directory;
it never recurses.

## Projects

Project Tools use a model-chosen slug below `projects/<slug>/`. The slug must
match the lowercase safe pattern and cannot use Fleet-managed root names.
Deliverable files must be below that slug; the Projects root itself cannot be
deleted or written as a file.

```text
list_project_files
stat_project_file
read_project_text
write_project_text
delete_project_path
edit_project_text
```

The operation and pagination semantics match Session Workspace. A Project
write is immediate and independent of Turn Commit. Keep temporary state in the
Session Workspace instead of polluting a long-lived Project.

## REST client workflow

The public `/api/files` API exposes the independent `files/` namespace:

| HTTP operation | Use |
| --- | --- |
| `GET /api/files?path=...` | List immediate entries, up to 100 per page |
| `GET /api/files/stat?path=...` | File or directory metadata; files include checksum |
| `GET /api/files/content?path=...&cursor=...` | UTF-8 page, up to 10,000 characters |
| `PUT /api/files/content` | Create or overwrite with optional checksum precondition |
| `POST /api/files/append` | Append with optional checksum precondition |
| `PATCH /api/files/content` | Replace one unique text occurrence |
| `DELETE /api/files/content` | Delete one file or empty directory |

Successful mutations return the fresh SHA-256. Send it back as
`expected_sha256` for optimistic concurrency. A stale token, ambiguous patch,
missing patch text, or non-empty directory returns a conflict and leaves bytes
unchanged. Unsafe paths and root deletion are invalid requests. This API
cannot address `attachments`, `artifacts`, `sessions`, `memory`, or other
Fleet-managed namespaces.

## Draft-to-publication workflow

```mermaid
flowchart LR
    Q[request] --> W[Session Workspace draft]
    W --> P[Project deliverable]
    W --> A[publish_workspace_artifact]
    A --> C[Turn Commit]
    C --> D[Artifact download]
```

For an iterative report, append or edit Workspace text and use checksum
preconditions. Once the file is complete, read it back (or use its known
checksum), publish it as a private Artifact Candidate, and let Turn Commit
make it visible. A Workspace file remains useful even if publication or the
Run fails.

## Source map

| Responsibility | Source |
| --- | --- |
| Session Workspace Tool contract | `src/fleet_rlm/files/workspace_tools.py` |
| Project Tool contract | `src/fleet_rlm/files/project_tools.py` |
| Public files service | `src/fleet_rlm/files/workspace_access.py` |
| Public REST routes | `src/fleet_rlm/api/routes/workspace_files.py` |
| Path safety and Volume layout | `src/fleet_rlm/files/workspace_validation.py` and `src/fleet_rlm/files/volume_paths.py` |
| API behavior tests | `tests/contracts/backend/test_workspace_files_api.py` |
| Tool behavior tests | `tests/unit/backend/files/test_workspace_tools.py` and `tests/unit/backend/files/test_project_tools.py` |

See [Workspace and Project files](systems--files-workspace) and [Artifact
publication](features--artifacts-publication).
