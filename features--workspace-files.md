# Workspace files
Active contributors: Zachary BENSALEM, Zochory

## Purpose

The Session Workspace is durable private file state for one Session, stored under
`sessions/{session_id}/workspace/` on the mounted Workspace Volume. It survives failed Runs and
Sandbox replacement, and it is independent of Turn Commit: a `write_workspace_text` result is
durable the moment the mounted agent acknowledges it, even if the Turn later fails. The
`projects/` tree sits beside it on the same Volume as the browsable home for cross-Session
deliverables. Together they give the model a place to stage working files and a place to publish
finished ones, without any of it becoming a public Artifact until Turn Commit promotes a staged
candidate.

## How it works

Every Turn binds two hosts into `dspy.Tool` wrappers. `WorkspaceToolHost` in
`src/fleet_rlm/workspace/workspace.py` exposes seven tools over one authorized
`SessionWorkspaceFS`: `list_workspace_files` and `read_workspace_text` are paged (limit 1-100 with
an opaque `after` cursor for lists; `max_chars` 1-10000 with a base64 JSON `next_cursor` for
reads), `stat_workspace_file` returns bounded metadata, `write_workspace_text` (with an
`overwrite` flag, refusing existing files otherwise), `append_workspace_text`,
`delete_workspace_path`, and `edit_workspace_text`. `ProjectToolHost` in
`src/fleet_rlm/workspace/projects.py` mirrors the same surface minus append, bound to one
`SessionWorkspaceFS` rooted at `projects/`: `list_project_files`, `stat_project_file`,
`read_project_text`, `write_project_text`, `delete_project_path`, `edit_project_text`. Project
paths must name `projects/<slug>/<path>` (a redundant leading `projects/` is tolerated); the first
segment passes through `validate_project_slug` in `src/fleet_rlm/workspace/paths.py`. Scratch
belongs in the Session Workspace; durable cross-Session deliverables belong in a Project.

Mutation preconditions are the interesting part. `edit_workspace_text`,
`delete_workspace_path`, and their Project variants accept an optional `expected_sha256`, and the
write/append adapters accept one too. The compare-and-mutate sequence does not happen on the
host: `src/fleet_rlm/workspace/storage.py` forwards each operation to
`run_workspace_agent_async`, which executes the stdlib-only program in
`src/fleet_rlm/daytona/workspace_agent/runtime.py` inside the mounted I/O Sandbox. That agent
opens the target with `O_NOFOLLOW`, takes an exclusive `flock` on the file inode, revalidates
device/inode/size identity after locking, and only then compares the checksum and mutates. There
is no host-side read-then-write gap, so no cross-Sandbox TOCTOU window.

Strictness is deliberate:

- Deletes target regular files and EMPTY directories only. Non-empty directories fail with
  `conflict`/`not_empty`, symlinks, FIFOs, and other non-regular nodes fail closed (`unsafe`),
  and there is no recursion or force flag. This is the WS-7 deviation: it ended the earlier
  "no delete tool" invariant, with delete/edit added under checksum-guarded, fail-closed
  semantics.
- Edits replace exactly one unique occurrence of `old`; zero matches fail `missing`, more than
  one fail `ambiguous`.
- Oversized files fail `too_large`; invalid cursors fail `invalid_cursor`. All failures are
  closed public codes via `WorkspaceToolError`, never raw exceptions.
- Write publication degrades in capability order inside the agent: temp file + atomic
  `os.replace`, then a direct `O_TRUNC` overwrite (surfacing a `non_atomic_overwrite` warning,
  keeping the new content if only a directory `fsync` fails), then unlink-and-recreate for
  WORM-like Volume backends that reject every in-place write-open.
- Read cursors are self-verifying (path, offset, and a re-encode equality check), so a forged or
  stale cursor fails closed instead of seeking wrongly.

```mermaid
graph LR
  RLM[dspy.RLM] -->|dspy.Tool call| WH[WorkspaceToolHost]
  RLM --> PH[ProjectToolHost]
  WH --> FS[DaytonaSessionWorkspaceFS]
  PH --> FS
  FS -->|operation payload| WA[workspace agent in mounted Sandbox]
  WA -->|flock + inode revalidation + checksum compare| VOL[(Workspace Volume)]
  WA -->|atomic replace / O_TRUNC / recreate| VOL
```

Separately, `ArtifactToolHost` in `src/fleet_rlm/artifacts/tools.py` stages an
existing Workspace file as a private Artifact Candidate: it re-reads the bytes, verifies an
optional `expected_sha256` with `hmac.compare_digest`, and appends to the Run's candidate ledger.
Turn Commit remains the only publication boundary; see
[artifact publication](features--artifacts-publication).

## Integration points

- Tool event views (`WorkspaceToolHost.event_views`) project only bounded metadata (paths, byte
  sizes, a `checksum_precondition` boolean); edit fragment contents stay private and appear as
  `old_chars`/`new_chars` counts. These flow into the live SSE stream described in
  [canonical events](features--canonical-events).
- The REST side reuses the same `SessionWorkspaceFS` port through the async adapter
  `AsyncDaytonaSessionWorkspaceFS`; the synchronous `DaytonaSessionWorkspaceFS` is a thin bridge
  for DSPy worker threads.
- The `/api/volume/tree` route exposes a bounded read-only logical path view, not a general
  filesystem browser.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/workspace/workspace.py` | Session Workspace tool host, error mapping, event views |
| `src/fleet_rlm/workspace/projects.py` | Projects-root tool host with slug-validated paths |
| `src/fleet_rlm/artifacts/tools.py` | Workspace Artifact Candidate staging |
| `src/fleet_rlm/attachments/tools.py` | Attachment read tools |
| `src/fleet_rlm/workspace/storage.py` | Async + sync `SessionWorkspaceFS` adapters over the mounted Volume |
| `src/fleet_rlm/daytona/workspace_agent/runtime.py` | In-Sandbox stdlib agent: locking, compare+mutate, fallback publication |

See [Files and workspace](systems--files-workspace) for the systems-level model and volume
layout, and [Attachments](features--attachments) for the upload side.
