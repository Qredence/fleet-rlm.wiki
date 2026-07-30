# Workspace files and memory

The Daytona Run Environment gives each Session a durable file space and a shared append-only memory file. Both live under the Workspace Volume Scope, so content survives backend restarts. The Deno Run Environment registers neither surface.

## Session Workspace

Session Workspace is the durable per-Session file area under the Daytona Volume. The RLM sees it through host tools implemented in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/workspace_tools.py`, backed by `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/workspace_fs.py`.

The contract is append and update only:

- List files, stat a path, read a file, and write a file with overwrite or append.
- There is no delete tool. Nothing the RLM or an operator writes can be removed through the tool surface.
- Reads are paged: large files return a slice plus a `next_cursor`, and callers follow the cursor until `eof`. Invalid cursors fail with a typed `invalid_cursor` error.
- Writes are capped at 10 MiB per file by default.

Operators reach the same files through the HTTP file API (`/api/files`, `/api/volume/tree`) and through the TUI `/volume` command. This is the recommended path for long operator reports: the RLM writes the full report into Session Workspace, then `SUBMIT`s only a short summary, because oversized `SUBMIT` payloads fail with public Turn output budget errors.

## Workspace Memory

Workspace Memory is a single fixed file, `MEMORIES.md`, at the Volume workspace root. Its store lives in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/workspace_memory.py`, and the RLM reaches it through two tools in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/memory_tools.py`:

- `update_workspace_memory` appends one UTC-timestamped record. Records are limited to 4 KiB each. Appends are durable immediately and do not wait for Turn Commit, so a failed Turn still leaves its memory records behind.
- `read_workspace_memory` returns the newest records that fit inside a 256 KiB byte budget, with `truncated`, `bytes_returned`, and `byte_budget` metadata when older records are omitted.

Appends are serialized process-locally, so concurrent Turns never interleave a record. There is no automatic compaction and no Turn-start recall: memory is added and read only through explicit tool calls.

## Durability semantics

Session Workspace files commit with the Volume, not with the Turn. Workspace Memory commits on append, before the Turn finishes. Volume backends that reject atomic `os.replace` fall back to a non-atomic overwrite that keeps the new content when only the final `fsync` fails.

## Related pages

- [Session Workspace and memory internals](systems--files-workspace)
- [Volumes and Workspace](systems--daytona-runtime--volumes-and-workspace)
- [Glossary](overview--glossary)
