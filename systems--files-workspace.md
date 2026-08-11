# Workspace and Project files
Active contributors: Zachary BENSALEM

Fleet exposes two immediate durable file namespaces on the Workspace Volume:

- **Session Workspace**: private scratch and intermediate state under
  `sessions/{session_id}/workspace/`;
- **Projects**: browsable cross-Session deliverables under
  `projects/{slug}/`.

Both survive a failed Run and Sandbox replacement. Neither is Session History,
and neither becomes a committed Artifact unless the model explicitly publishes
Workspace text through `publish_workspace_artifact`.

## Namespace and paths

The public REST `/api/files` surface addresses only the independent `files/`
root. It is intentionally separate from Fleet-managed roots and from the
model-facing Session Workspace and Project Tools. The `/api/volume/tree`
endpoint is a bounded, read-only logical view for operators; it is not a
general-purpose filesystem browser.

Session Workspace paths are relative POSIX paths. They reject absolute paths,
backslashes, NUL, `.`/`..` components, duplicate separators, trailing
slashes, `.fleet`, more than eight segments, segments over 255 UTF-8 bytes, or
paths over 1,024 UTF-8 bytes. Project paths validate the first segment as a
lowercase project slug (`[a-z0-9][a-z0-9._-]{0,63}`) and reserve system root
names such as `sessions`, `files`, `artifacts`, `attachments`, and `memory`.

## Common operation contract

Each namespace has list, stat, paged UTF-8 read, write, delete, and unique-text
edit operations. Reads return metadata plus bounded content:

- list pages are capped at 100 entries and continue with a path cursor;
- read pages are capped at 10,000 characters and continue with a cursor tied to
  the path and current byte size;
- file values must remain within the configured maximum file size;
- writes create parent directories and support create-only or overwrite mode;
- append adds text immediately and returns updated metadata; and
- edit replaces exactly one occurrence of `old`, refusing missing or ambiguous
  matches.

The REST API additionally returns file checksums for stat and mutations.
`expected_sha256` is an optional compare-and-mutate precondition for write,
append, delete, and patch. A stale checksum returns 409 without changing the
file. Successful write/append/patch responses include a fresh checksum so
clients can chain updates.

Delete is deliberately narrow: only regular files and empty directories may be
removed. It never recursively deletes, follows symlinks, or accepts FIFOs,
devices, or other non-regular nodes. The Session Workspace and Project Tool
surfaces use the same contract and map failures to closed Tool errors such as
`not_found`, `conflict`, `is_directory`, `invalid_path`, and `unavailable`.

## Storage safety and concurrency

Daytona operations run through the mounted Workspace agent. A mutation keeps
the compare and write inside one operation, uses target locks and inode
revalidation, and avoids a host-side read followed by an unrelated write.
Reads similarly revalidate the opened file identity and size. Symlink
components are rejected before file access.

The agent normally publishes replacement bytes atomically. Volume backends that
reject `os.replace` or in-place writes use a bounded overwrite fallback; a
successful fallback keeps the new bytes and reports a warning, while failed
recreation attempts restore the previous bytes best-effort. Appends are
serialized process-locally on a Fleet host; the shared Volume is the durable
state across Sandbox replacement, but independent Fleet host processes are not
coordinated by this contract.

## Tools and user intent

Generated code receives explicit host-owned Tools only when the Daytona
Workspace capability is available. Tool descriptions tell the model not to
explore durable state for a self-contained request:

| Namespace | Tool family | Intended use |
| --- | --- | --- |
| Session Workspace | `list_workspace_files`, `stat_workspace_file`, `read_workspace_text`, `write_workspace_text`, `append_workspace_text`, `delete_workspace_path`, `edit_workspace_text` | Scratch, intermediate notes, incremental reports, failed-Run recovery |
| Projects | `list_project_files`, `stat_project_file`, `read_project_text`, `write_project_text`, `delete_project_path`, `edit_project_text` | Named durable deliverables shared across Sessions |
| Public `files/` API | `/api/files` list/stat/content/append/delete/patch | Client-managed Workspace files |

Tool event views expose only namespace, normalized paths, sizes, cursors,
checksum-precondition presence, and bounded outcome metadata. File bodies and
edit fragments remain private to the Run.

## Source map

| Responsibility | Source |
| --- | --- |
| Session Workspace values and capability text | `src/fleet_rlm/files/workspace_models.py` |
| Path validation and limits | `src/fleet_rlm/files/workspace_validation.py` and `src/fleet_rlm/files/volume_paths.py` |
| Session Workspace Tools | `src/fleet_rlm/files/workspace_tools.py` |
| Project Tools | `src/fleet_rlm/files/project_tools.py` |
| Public `files/` service and local adapter | `src/fleet_rlm/files/workspace_access.py` |
| Daytona mounted adapter | `src/fleet_rlm/daytona/workspace_fs.py` |
| Atomic remote agent | `src/fleet_rlm/daytona/workspace_agent.py` |
| Public route | `src/fleet_rlm/api/routes/workspace_files.py` |
| API and concurrency tests | `tests/contracts/backend/test_workspace_files_api.py` and `tests/unit/backend/daytona/test_workspace_gateway_concurrency.py` |

See [Workspace file workflows](features--workspace-files), [Daytona
volumes](daytona-runtime/volumes-and-workspace.md), and [Artifact
publication](features--artifacts-publication).
