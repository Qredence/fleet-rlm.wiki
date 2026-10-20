# Workspace dataset

Active contributors: Zachary Bensalem

## Purpose

A dataset in Fleet RLM Lite is not an uploaded object in a database. It is a file
in the Session workspace plus a small metadata marker that travels into the
sandbox. The model receives a handle with a path, a description, a size, and a
digest, and it opens the file in Python. This keeps large inputs out of the prompt
and out of PostgreSQL while still giving the model a typed, inspectable object.

The implementation is `WorkspaceDataset`, `_FlexDatasetInput`, and the remote
`WorkspaceDatasetView` in `src/fleet_rlm/workspace.py`.

## The four-field descriptor

`WorkspaceDataset` is a frozen dataclass with exactly four public fields:

| Field | Meaning |
| --- | --- |
| `workspace_path` | Workspace-relative path, normalized on construction |
| `description` | Human-readable note, at most 2,000 characters |
| `size_bytes` | Declared size, non-negative |
| `sha256` | Declared content digest, empty when unknown |

`to_descriptor()` returns those four fields as a plain dict. That is the persisted
shape: the API context selection stores it, replay snapshots store it, and the
`/context` route reports it. Serialization to the sandbox is a separate method, so
the public contract does not depend on DSPy's transport format.

`__post_init__` strips a leading `/workspace/`, validates the remainder with
`_workspace_relative_path`, rejects negative sizes and descriptions over 2,000
characters. Construction is therefore the validation point.

## Path validation helpers

Three functions in `src/fleet_rlm/workspace.py` define what a legal path is:

- `validate_session_id(session_id)` accepts 1 to 64 characters of letters, digits,
  dots, underscores, and hyphens, starting with a letter or digit, and rejects `.`,
  `..`, and any parent syntax. It is the input to the Volume subtree
  `sessions/<id>`.
- `_workspace_relative_path(relative_path)` requires a non-empty POSIX relative
  path no longer than 1,024 characters, with no backslash, NUL, or control
  characters, whose first segment is one of `files`, `artifacts`, `memory`,
  `skills`, `buffers`, `sessions`, and with no empty, `.` or `..` segment.
- `_child_input_path(path)` accepts the absolute `/workspace/...` form the model
  sees, strips that prefix, then requires the result to start with `files/`,
  `skills/`, or `artifacts/`. Child sandboxes may not receive `memory/` or
  `sessions/` content.

The remote `Workspace` class repeats the same checks inside the sandbox, adds
symlink rejection at every path segment, and compares `os.path.commonpath` against
`/workspace` before returning a resolved file. Host validation is convenience and
correctness; sandbox validation is the security boundary, because model-written
code runs there.

## DSPy SandboxSerializable hooks

`WorkspaceDataset` subclasses `dspy.SandboxSerializable` and implements four hooks:

| Hook | Behavior |
| --- | --- |
| `sandbox_setup()` | Returns `"import json"`; the interpreter preamble already defines `WorkspaceDatasetView` |
| `to_sandbox()` | Returns UTF-8 JSON with `path`, `description`, `size_bytes`, `sha256` |
| `sandbox_assignment(var_name, data_expr)` | Returns `<var> = WorkspaceDatasetView(json.loads(<expr>))` |
| `rlm_preview(max_chars=500)` | One-line summary naming `.path`, `.preview()`, `.chunks()`, `.lines()`, `.search()` |

The remote view is constructed in the sandbox from the marker; the file itself is
already in the workspace. `to_sandbox` never sends bytes, and the digest proves
which revision the model is reading.

## File-backed view

`WorkspaceDatasetView` is defined inside the `WORKSPACE_CODE` string that the
interpreter installs in the remote daemon. It is a thin reader over the resolved
path:

- The constructor resolves the path through `workspace.resolve`, then recomputes
  the digest and raises `ValueError("dataset source changed")` if a declared
  `sha256` no longer matches. A stale selection fails loudly instead of being
  analyzed as the wrong file.
- `preview(max_bytes=2000)` returns a bounded text prefix.
- `chunks(chunk_bytes=1048576)` yields bytes, with a chunk size between 1 byte and
  1 MiB.
- `lines()` yields lines but rejects any line over 1,000,000 bytes and tells the
  caller to use `chunks()`.
- `search(query, limit=20)` returns `(line_number, line_prefix)` pairs, at most
  1,000, truncating each match to 2,000 characters.

The view exposes no write method. A dataset is an input; outputs belong under
`artifacts/` or `files/`.

## The 25 MB bound

The workspace enforces 25,000,000 bytes at three places:

- `Workspace.read` rejects `max_bytes` outside `0..25_000_000`.
- `Workspace.write` rejects content larger than 25,000,000 bytes.
- Appending rejects a result that would exceed 25,000,000 bytes for that file.

Other limits are layered on top: `Workspace.tree` stops after 5,000 files, artifact
evidence caps a single artifact at 64,000 bytes and total evidence at 256,000
bytes, and child artifact promotion caps at 25 MB and 100 files per child. The API
schema mirrors the 25 MB write bound with `max_length=25_000_000` on text content.
The 8 MB replay snapshot limit is separate and applies to a selected replay.

## Why Flex needs a `dspy.Type` wrapper

Flex restores custom types across its boundary using DSPy's sandbox
serialization protocol, which expects a `dspy.Type` model. `WorkspaceDataset` is a
plain dataclass with its own `description` field, and the two would collide:
`dspy.Type.description()` is a class method with a different meaning.

`_FlexDatasetInput(Type, SandboxSerializable)` solves this by holding a `dataset`
field and delegating all four hooks to it. Its `format()` returns a stable string,
`"WorkspaceDataset:" + json.dumps(descriptor, sort_keys=True)`, so Flex can hash
and compare the value. `__get_pydantic_core_schema__` deliberately returns
`handler(source_type)` rather than the `SandboxSerializable` pass-through schema,
so Pydantic validates the model as a normal `Type`.

The net effect: Flex receives a restorable host object, the inner RLM still invokes
the dataset's native hooks, and `WorkspaceDataset` keeps its public fields. The
wrapper carries only metadata; the file-backed view is built by the RLM in its own
interpreter.

## Lifecycle of a dataset in a Turn

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Runtime
    participant Engine
    participant Sandbox
    Client->>API: PUT /sessions/{id}/context {path, description}
    API->>Runtime: select WorkspaceDataset
    Runtime->>Sandbox: stat file, read sha256
    Runtime->>Runtime: store descriptor on SessionRuntime.context
    Client->>API: POST turn
    API->>Engine: forward(context=WorkspaceDataset)
    Engine->>Sandbox: stat again, compare digest
    Engine->>Sandbox: render assignment with WorkspaceDatasetView
    Sandbox-->>Engine: model reads .path, .preview(), .search()
    Engine-->>API: answer plus execution evidence
```

The digest is checked when the context is selected and again at the start of the
Turn. Either check failing produces a "Dataset source changed" error rather than an
answer over different bytes.

## Interaction with routes

`DirectAnswer` has no `context` field, and the engine refuses to take the `direct`
route when a dataset is selected. The dataset is meaningful only to Flex or RLM,
which can execute Python. Selection is per Session, not per Turn; changing it is a
workspace mutation and takes the same `turn_lock` as a Turn.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/workspace.py` | Validation helpers, remote `Workspace` and view, `WorkspaceDataset`, Flex wrapper |
| `src/fleet_rlm/session.py` | Holds `SessionRuntime.context` |
| `src/fleet_rlm/engine/programs.py` | Digest recheck before execution |
| `src/fleet_rlm/api/routes/sessions.py` | Context selection and clearing |
| `src/fleet_rlm/api/schemas.py` | `ContextRequest` and `ContextSelected` |
| `src/fleet_rlm/sandbox/interpreter.py` | Installs the workspace preamble in the sandbox |

## Related

- [Workspace datasets](systems--session-and-workspace--workspace-datasets)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Routes and signatures](primitives--routes-and-signatures)
- [Artifacts and evidence](primitives--artifacts-and-evidence)
- [Data models](reference--data-models)
