# Workspace datasets

Active contributors: Zachary Bensalem

A `WorkspaceDataset` is a small, content-addressed handle to a file in the Session workspace. It is
what the engine receives when a Session has a selected context, and what generated Python receives as
a lazily constructed `WorkspaceDatasetView`. The design exists so that a large file never enters the
prompt and never gets copied into the sandbox: the model gets a path, a size, a digest, and a short
description, then reads the file in Python.

## Purpose

Passing file contents into a DSPy input field is expensive and lossy. Passing a bare path is unsafe and
unverifiable. A `WorkspaceDataset` sits between those options. It carries enough metadata to be
serialized by DSPy's sandbox support, enough identity to detect a changed source, and enough of an
interface for the sandbox code to page through the file without loading it whole.

## Directory layout

| Path | Contents |
| --- | --- |
| `src/fleet_rlm/workspace.py` | `WorkspaceDataset`, `_FlexDatasetInput`, `WORKSPACE_CODE` with `WorkspaceDatasetView` |
| `src/fleet_rlm/api/routes/sessions.py` | `PUT` and `DELETE /sessions/{id}/context` |
| `src/fleet_rlm/api/schemas.py` | `ContextRequest`, `ContextSelected` |
| `src/fleet_rlm/engine/turn.py` | Passes `runtime.context` into the engine and records its descriptor |
| `src/fleet_rlm/engine/programs.py` | Blocks the direct route when context is selected |
| `src/fleet_rlm/sandbox/repl.py` | Installs `WORKSPACE_CODE` into every interpreter context |
| `src/fleet_rlm/sandbox/manager.py` | Stats workspace files for selection |
| `src/fleet_rlm/replay.py` | Validates a snapshot's dataset descriptor and digest |

## Key abstractions

### The four-field descriptor

`WorkspaceDataset` is a frozen dataclass with exactly four fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `workspace_path` | `str` | Workspace-relative path, first segment one of the allowed roots |
| `description` | `str` | Caller-supplied description, at most 2,000 characters |
| `size_bytes` | `int` | Size at selection time, non-negative |
| `sha256` | `str` | Digest at selection time |

`__post_init__` strips a leading `/workspace/`, applies `_workspace_relative_path`, and rejects a
negative size or an over-long description. `to_descriptor()` returns those four fields as a dictionary.
That descriptor is what gets persisted in `fleet_lite_runtime_settings` and recorded in a Turn record;
it is deliberately separate from the sandbox serialization format.

```mermaid
graph LR
    SEL[PUT /sessions/id/context] --> STAT[sandbox_mgr.stat_workspace_file]
    STAT --> DS[WorkspaceDataset]
    DS --> DESC[to_descriptor]
    DESC --> PG[(runtime_settings JSONB)]
    DS --> RT[runtime.context]
    RT --> ENG[engine turn]
    ENG --> DSPY[DSPy sandbox serialization]
    DSPY --> VIEW[WorkspaceDatasetView in sandbox]
    VIEW --> FILE[(Volume file)]
```

### `dspy.SandboxSerializable` implementation

`WorkspaceDataset` implements the DSPy protocol with these methods:

- `sandbox_setup()` returns `"import json"`. The real view class is not imported here because Fleet's
  interpreter preamble already installs `WorkspaceDatasetView`; the method exists to satisfy the
  protocol and to make the JSON dependency explicit.
- `to_sandbox()` returns UTF-8 JSON containing `path`, `description`, `size_bytes`, and `sha256`. The
  source file itself is not included. This is the "file-backed view, not eager load" contract.
- `sandbox_assignment(var_name, data_expr)` returns
  `f"{var_name} = WorkspaceDatasetView(json.loads({data_expr}))"`.
- `rlm_preview(max_chars=500)` returns a one-line summary naming the path, size, description, and the
  available methods. `__str__` returns the same string.
- `flex_input()` returns a `_FlexDatasetInput` wrapper, described below.

The descriptor is not the wire format. `to_sandbox` renames `workspace_path` to `path`, and a change to
the descriptor shape does not automatically change what the sandbox sees.

### `WorkspaceDatasetView`

`WorkspaceDatasetView` is defined in `WORKSPACE_CODE`, which Fleet installs into the sandbox preamble.
Its constructor takes the metadata dictionary and:

1. Resolves `metadata["path"]` through `workspace.resolve`, which rejects traversal, symlinks, and
   non-file targets.
2. Calls `workspace.stat` on the path and compares the resulting digest with `metadata["sha256"]` when
   a digest is present.
3. Raises `ValueError("dataset source changed")` on a mismatch.

That check is the dataset hash recheck at execution time. A file edited between selection and a Turn
is detected when the view is built, not silently read under the old descriptor.

The view's interface is intentionally streaming:

- `preview(max_bytes=2000)` reads at most that many bytes as text.
- `chunks(chunk_bytes=1_048_576)` yields binary chunks, with the chunk size bounded to 1 through
  1,048,576 bytes.
- `lines()` yields decoded lines and raises if a single line exceeds 1,000,000 characters, directing
  the model to `chunks()` instead.
- `search(query, limit=20)` scans lines for a substring, returns `(line_number, first_2000_chars)`
  tuples, and bounds `limit` to 1 through 1,000.

All reads go through the sandbox `Workspace` class, so the same 25,000,000-byte ceiling applies.

## Size and path limits

| Limit | Value | Where enforced |
| --- | --- | --- |
| Read size | 25,000,000 bytes | `Workspace.read` in `WORKSPACE_CODE` |
| Write size | 25,000,000 bytes | `Workspace.write` |
| Append quota | 25,000,000 bytes total | `Workspace.write` when appending |
| Chunk size | 1,048,576 bytes | `WorkspaceDatasetView.chunks` |
| Line length | 1,000,000 characters | `WorkspaceDatasetView.lines` |
| Workspace tree entries | 5,000 | `Workspace.tree` |
| Description | 2,000 characters | `WorkspaceDataset.__post_init__` |
| Upload | 25,000,000 bytes | `POST /sessions/{id}/attach` and `max_upload_bytes` |
| Write route | 25,000,000 bytes | `PUT /sessions/{id}/workspace/files/{rel_path}` |

Path rules come from `_workspace_relative_path`: at most 1,024 characters, no backslash, no NUL, no
control characters, and a first segment in `files`, `artifacts`, `memory`, `skills`, `buffers`, or
`sessions`. Every segment must be non-empty and not `.` or `..`. The remote `Workspace.resolve`
re-implements the same checks and adds symlink and `commonpath` verification, because the host cannot
trust a path the model composed inside the sandbox.

`_child_input_path` is the narrower rule for delegation. It accepts a path beginning with
`/workspace/`, strips that prefix, validates it with `_workspace_relative_path`, then requires the
result to start with `files/`, `skills/`, or `artifacts/`. A child agent cannot be given `memory/`,
`buffers/`, or `sessions/` paths even though those roots are otherwise legal in the workspace.

## Context selection

Context is selected through the Session API, not through a Turn input. `PUT
/sessions/{session_id}/context`:

1. Takes the Session lock, or returns 409 after 2 seconds.
2. Calls `runtime.sandbox_mgr.stat_workspace_file(body.path)` to obtain the current size and digest.
3. Builds `WorkspaceDataset(workspace_path=body.path, description=body.description,
   size_bytes=..., sha256=...)`.
4. Saves `{"mode": runtime.execution_mode, "context": context.to_descriptor()}` through the harness.
5. Assigns `runtime.context`.
6. Returns `path`, `size_bytes`, and `sha256`.

The settings save happens before the live assignment, so a failed write leaves the runtime unchanged.
`DELETE /sessions/{session_id}/context` saves `context: null` and clears the field. Both routes report
409 while a Turn holds the lock.

On rebuild, `_build` reads the stored descriptor and reconstructs the dataclass with
`WorkspaceDataset(**saved["context"])`. Any descriptor that no longer validates raises during build
rather than producing a runtime with a bad context.

## Effect on routing

A selected context changes the route. `AdaptiveFleetEngine._route` overrides a direct result when
context is present:

```python
if context is not None and route is Route.DIRECT:
    reason = "selected_context"
    route = Route.RLM
```

The recorded routing evidence carries `effective_route` and `override_reason`. The summary states that
context is selected and the context-free direct route is being replaced with bounded RLM execution.
This is a deterministic invariant, not a model decision: `DirectAnswer` never receives the dataset, so
allowing direct with a selected context would silently drop the file.

Strict `rlm` and `flex` modes bypass triage, so the override matters mainly in `hybrid` mode. The
evaluation scorer guidance states the same rule: selected datasets must not use the direct route.

## The Flex wrapper

Flex restores host objects into its own pipeline before the inner program runs, and it uses DSPy's
`dspy.Type` abstraction for custom inputs. `WorkspaceDataset` has a field named `description`, and
DSPy's `Type` also uses `description` as a method. Wrapping the dataset in a `Type` subclass that
stores it as a field would collide.

`_FlexDatasetInput(Type, SandboxSerializable)` avoids the collision:

- It is a Pydantic model with `model_config = ConfigDict(frozen=True)` and one field, `dataset:
  WorkspaceDataset`.
- `__get_pydantic_core_schema__` returns `handler(source_type)`, forcing `Type`'s model schema rather
  than `SandboxSerializable`'s pass-through field schema. Without this, Pydantic would treat the
  wrapper as a scalar and ignore the nested model.
- `format()` returns `"WorkspaceDataset:" + json.dumps(descriptor, sort_keys=True,
  separators=(",", ":"))`, a stable string form for Flex to carry.
- `sandbox_setup`, `to_sandbox`, `sandbox_assignment`, and `rlm_preview` delegate to the wrapped
  dataset.

`WorkspaceDataset.flex_input()` returns this wrapper. The dataset's own public contract is unchanged;
only Flex sees the `Type`. The wrapper sends only the metadata marker through Flex, and the inner RLM
constructs the file-backed view in its own interpreter.

```mermaid
sequenceDiagram
    participant Host as Host process
    participant Flex as dspy.Flex
    participant RLM as inner dspy.RLM
    participant Box as Sandbox

    Host->>Flex: flex_input() _FlexDatasetInput
    Flex->>RLM: restored wrapper
    RLM->>RLM: dataset.flex hooks
    RLM->>Box: to_sandbox() metadata JSON
    Box->>Box: WorkspaceDatasetView(json.loads(...))
    Box->>Box: verify sha256 against file
    Box-->>RLM: streamed reads
```

## Replay interaction

A Turn record stores `dataset_context`, the descriptor, and `context_files`, the pre-execution digests
of every advertised workspace path. Replay validation in `src/fleet_rlm/replay.py` requires that the
descriptor's `workspace_path` is present in `context_files` and that its `sha256` equals the recorded
digest. A replay whose file has changed cannot be accepted as evidence, and a replay snapshot must be
selected explicitly with `record_replay=true`; ordinary Turns store hashes only.

## Entry points for modification

- Add a sandbox view method: `WorkspaceDatasetView` in `WORKSPACE_CODE` in
  `src/fleet_rlm/workspace.py`, and update `rlm_preview` so the model discovers it.
- Change serialization: `to_sandbox` and `sandbox_assignment`, and the matching constructor call.
- Change the descriptor: `to_descriptor`, `__post_init__`, the context routes, and replay validation
  must move together.
- Change the Flex behavior: `_FlexDatasetInput` and `flex_input`.
- Change size limits: the bounds in `Workspace.read`, `Workspace.write`, and `WorkspaceDatasetView`,
  plus `max_upload_bytes` in `src/fleet_rlm/config.py`.

## Key source files

| Path | Contents |
| --- | --- |
| `src/fleet_rlm/workspace.py` | Descriptor, protocol methods, Flex wrapper, remote view code |
| `src/fleet_rlm/api/routes/sessions.py` | Context selection and clearing |
| `src/fleet_rlm/api/schemas.py` | Context request and response models |
| `src/fleet_rlm/engine/programs.py` | Direct-route override when context exists |
| `src/fleet_rlm/engine/turn.py` | Context passed to the engine and recorded in the Turn |
| `src/fleet_rlm/sandbox/repl.py` | Preamble that installs the view |
| `src/fleet_rlm/sandbox/manager.py` | Workspace stat used at selection |
| `src/fleet_rlm/replay.py` | Descriptor and digest validation |
| `src/fleet_rlm/config.py` | Upload limit |

## Related

- [Session and workspace](systems--session-and-workspace)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Workspace file handling](features--workspace-file-handling)
- [Workspace dataset primitive](primitives--workspace-dataset)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Store](systems--store)
- [Data models](reference--data-models)
- [Architecture](overview--architecture)
