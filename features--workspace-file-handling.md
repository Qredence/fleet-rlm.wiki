# Workspace files

Active contributors: Zachary Bensalem

A Session workspace is a set of files under `/workspace` inside the Daytona Volume, split into
`files/`, `artifacts/`, `memory/`, `skills/`, `buffers/`, and `sessions/`. Users attach and edit
files, select one as the Turn context, and download produced artifacts. The model sees the same
tree and can read or write it from generated Python.

## Purpose

The workspace is the shared medium between the user, the model, and the sandbox. It carries:

- Attachments uploaded by the user, stored under `files/`.
- The optional context dataset selected for the Session.
- Skills synchronized before the model runs.
- Artifacts the model produces.
- Memory and internal buffers managed by the runtime.

File content lives on the Daytona Volume, not in PostgreSQL. Durable Turn records store paths and
SHA-256 digests, and an opted-in replay snapshot stores bounded copies of workspace bytes in
PostgreSQL for optimization. Ordinary serving does not load file bytes into the store.

## Workspace areas

| Area | Purpose | User-facing |
| --- | --- | --- |
| `files/` | Attachments and uploaded inputs | `/attach`, `/put`, `/files`, `/get` |
| `artifacts/` | Files produced for the user; child promotions land under `artifacts/{agent_id}/` | `/artifacts`, `/get` |
| `memory/` | Runtime-managed memory files | Not a direct command surface |
| `skills/` | Synchronized Skill bundles | `/skills` |
| `buffers/` | Intermediate working files | Internal |
| `sessions/` | Session-scoped internal space | Internal |

Path handling is POSIX-relative. Absolute `/workspace/` prefixes are normalized where the model
would use them. A path must start with an allowed root, may not contain `.` or `..` segments,
backslashes, NUL, or control characters, may not traverse symbolic links, and may not escape the
workspace root.

## Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant C as TUI
    participant A as API
    participant V as Daytona Volume
    participant T as Turn
    U->>C: /attach ./sales.csv
    C->>A: POST /sessions/id/attach
    A->>V: write files/sales.csv
    A-->>C: mounted_path and rel_path
    U->>C: /context files/sales.csv
    C->>A: set dataset context
    A->>V: stat path, size and SHA-256
    T->>V: verify digest before execution
    T->>T: run program with WorkspaceDataset handle
    T->>V: collect artifact evidence before teardown
    U->>C: /get artifacts/revenue.csv ./revenue.csv
    C->>A: GET workspace file
    A->>V: read capped bytes
    A-->>U: download
```

### Upload and attach

`POST /sessions/{session_id}/attach` streams the upload to a temporary host file and stores it as
`files/<basename>`. The effective limit is `min(settings.max_upload_bytes, 25 MB)`; exceeding it
returns 413. The response carries the mounted path and relative path.

`PUT /sessions/{session_id}/workspace/files/{rel_path}` writes text or base64 content and returns
the size and SHA-256. Supplying both content fields or neither returns 422. A body over 25 MB
returns 413.

`/put <local-path> [workspace-path]` is the terminal equivalent of an upload. `/attach` is the
shortcut for adding a file to `files/`.

### Context selection

`/context <workspace-path>` selects one file as the Turn context. The runtime builds a
`WorkspaceDataset` with `workspace_path`, `description`, `size_bytes`, and `sha256`. The descriptor
is persisted in four fields; the file stays in the sandbox.

Before execution, the engine re-stats the file remotely and compares its digest with the handle.
A changed source raises "Dataset source changed; select the new revision" instead of silently
answering about different bytes.

Inside the sandbox the model receives a `WorkspaceDatasetView`, not the whole file. The view
exposes:

| Method | Behavior |
| --- | --- |
| `.path` | Resolved absolute path in the sandbox |
| `.preview(max_bytes=2000)` | Bounded text preview |
| `.chunks(chunk_bytes)` | Chunked byte iteration, at most 1 MiB per chunk |
| `.lines()` | Line iteration, rejecting lines over 1 MB |
| `.search(query, limit=20)` | Matching lines with line numbers, at most 1,000 results |

A selected context also blocks the context-free `direct` route. See
[Hybrid routing](features--hybrid-routing).

### Execution and artifact evidence

Before the program runs, `_prepare_inputs` in `src/fleet_rlm/engine/turn.py` collects the workspace
manifest and a digest map for every file. Skills are synchronized first so their bytes are hashed
in the same snapshot.

After execution, the host collects bounded artifact evidence before the sandbox is torn down. The
Turn record and trace root output then carry `artifact_changes`:

| State | Meaning |
| --- | --- |
| `created` | Present after the Turn, absent before |
| `modified` | Present both times with different digests |
| `retained` | Present both times with the same digest |
| `deleted` | Present before, absent in complete evidence |
| `unknown` | Absent from evidence that is not complete |

Unchanged bytes cannot prove a new write, so a retained file is not presented as Turn output. An
incomplete evidence collection leaves unobserved inputs `unknown` rather than guessing deletion.

The public `artifacts` list is the Session inventory, including retained files from earlier Turns.
It is not a per-Turn output list; use `artifact_changes` for that question.

### Read, stat, and download

| Operation | API | TUI |
| --- | --- | --- |
| List files | `GET /sessions/{id}/files` | `/files` |
| Full tree | `GET /sessions/{id}/workspace/tree` | `/tree` |
| Stat one path | `GET /sessions/{id}/workspace/stat/{path}` | `/stat <path>` |
| Read one path | `GET /sessions/{id}/workspace/files/{path}` | `/cat <path>` |
| Write one path | `PUT /sessions/{id}/workspace/files/{path}` | `/put` |
| Delete one path | `DELETE /sessions/{id}/workspace/files/{path}` | `/rm <path>` |
| Download | Same GET endpoint, capped at 25 MB | `/get <path> [local]` |

`stat` computes size and SHA-256 remotely. It does not download the file to the host just to
produce metadata. Downloads stream to a temporary file with a 25 MB cap and `Content-Disposition`
attachment headers.

The sandbox-side `Workspace` helper provides `tree`, `stat`, `read`, `read_text`, `write`,
`append`, `delete`, `write_artifact`, `remember`, and `diff`. Writes use a temporary file and
atomic replace where the Volume supports it, with a direct write fallback when FUSE rejects the
rename.

## Limits

| Limit | Value |
| --- | --- |
| Upload and single-file write/read | 25 MB |
| Sandbox `read` bound | 25 MB maximum `max_bytes` |
| Workspace file count for remote commands | 5,000 before `tree` refuses |
| Dataset preview metadata | `description` at most 2,000 characters |
| Replay snapshot workspace input | 8 MB when capture is selected |

The 25 MB limit applies to one file. Child artifact promotion has its own 25 MB and 100-file cap.

## Integration points

- `WorkspaceDataset` implements `dspy.SandboxSerializable`; native RLM reconstructs the view once
  per invocation and Flex restores a small `dspy.Type` wrapper first.
- The Turn manifest lists paths only, so the model must inspect bytes rather than assume contents.
- Replay capture reads workspace bytes only when selected, verifies each digest during preparation,
  and keeps the snapshot in PostgreSQL with a 30-day expiry.
- Child agents receive only selected `files/`, `skills/`, or `artifacts/` inputs; see
  [Child delegation](features--child-delegation).

## Entry points for modification

- Change path validation or the remote `Workspace` helper in `src/fleet_rlm/workspace.py`.
- Change API limits or streaming behavior in `src/fleet_rlm/api/routes/workspace.py`.
- Change manifest, digest, or artifact-evidence assembly in `src/fleet_rlm/engine/turn.py` and
  `src/fleet_rlm/sandbox/manager.py`.
- Change client commands in `src/fleet_rlm/tui/commands.py`.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/workspace.py` | Path validation, `WORKSPACE_CODE`, `WorkspaceDataset`, view |
| `src/fleet_rlm/api/routes/workspace.py` | Files, stat, tree, write, delete, attach |
| `src/fleet_rlm/sandbox/manager.py` | Remote workspace reads, writes, digests, evidence |
| `src/fleet_rlm/engine/turn.py` | Manifest, context digests, `artifact_changes` |
| `src/fleet_rlm/tui/commands.py` | `/attach`, `/files`, `/tree`, `/cat`, `/stat`, `/put`, `/get`, `/rm`, `/context` |
| `src/fleet_rlm/replay.py` | Snapshot encoding and size limits |
| `tests/sandbox/test_workspace_files.py` | Workspace file behavior |
| `tests/sandbox/test_paths.py` | Path validation |
| `tests/lite/test_session.py` | Context and Session behavior |

## Related

- [Session and workspace](systems--session-and-workspace)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Store](systems--store)
- [Child delegation](features--child-delegation)
- [Workspace datasets](systems--session-and-workspace--workspace-datasets)
- [HTTP API](api)
- [Glossary](overview--glossary)
