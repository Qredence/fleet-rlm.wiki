# Session and workspace

Active contributors: Zachary Bensalem

A Session is Fleet's unit of isolation and continuity. It owns a Daytona sandbox, a private workspace
subtree on a Daytona Volume, a PostgreSQL Session row, a DSPy engine instance, and a Skill manager. The
`SessionRuntimeRegistry` in `src/fleet_rlm/session.py` builds those resources on first use and keeps
them for later Turns. `src/fleet_rlm/workspace.py` defines the path rules and the dataset handle shared
by the host and the sandbox.

## Purpose

Two concerns meet here. The Session registry answers "who owns this runtime, and is it still valid?"
The workspace module answers "which file paths are legal, and how does generated Python read a file
without pulling it into the prompt?" Splitting them keeps ownership and I/O validation independent:
the registry never parses file contents, and the workspace code never talks to Postgres.

## Directory layout

| Path | Responsibility |
| --- | --- |
| `src/fleet_rlm/session.py` | `SessionRuntime`, `SessionRuntimeRegistry`, settings overlay, lease monitor |
| `src/fleet_rlm/workspace.py` | Session ID validation, workspace path validation, sandbox `Workspace` code, `WorkspaceDataset` |
| `src/fleet_rlm/sandbox/manager.py` | Volume-backed workspace operations used by routes and the engine |
| `src/fleet_rlm/store/db.py` | `VolumePostgresHarness`, Session lease acquisition, runtime settings |
| `src/fleet_rlm/api/routes/sessions.py` | Session config, mode, model, context, history, eviction |
| `src/fleet_rlm/api/routes/workspace.py` | File list, stat, read, write, upload, delete |
| `tests/lite/test_session.py` | Registry, eviction, capacity, lost-lease behavior |
| `tests/lite/test_child_inputs.py` | Child input path rules |

## Key abstractions

### `SessionRuntime`

A slots dataclass with the live resources for one Session:

| Field | Type | Role |
| --- | --- | --- |
| `sandbox_mgr` | `DaytonaSandboxManager` | Root sandbox, budgets, workspace transfer, child agents |
| `harness` | `VolumePostgresHarness` | Session-scoped Store access with validation |
| `skill_mgr` | `SkillManager` | Bundled and user Skill synchronization |
| `engine` | `AdaptiveFleetEngine` | Triage, direct, Flex, and RLM programs |
| `turn_lock` | `threading.Lock` | Serializes Turns and workspace changes |
| `execution_mode` | `str` | `hybrid`, `rlm`, or `flex` |
| `context` | `WorkspaceDataset \| None` | Selected dataset descriptor |
| `lease` | `psycopg.Connection \| None` | Dedicated connection holding the advisory lock |
| `configuration_overrides` | `dict` | Effective model and mode overrides for reporting |
| `lease_lost` | `threading.Event` | Fence set when ownership is lost or closure begins |

The lock is a `threading.Lock`, not an `asyncio.Lock`, because sync routes run in FastAPI's threadpool
and the streaming Turn route acquires it from a worker thread.

### `SessionRuntimeRegistry`

Holds `settings`, an optional `Store`, lazily built root/sub/Jev LMs, and a dictionary of runtimes.
Two locks guard it:

- `_lock` guards the runtime dictionary and capacity check. The fast path takes only this lock.
- `_rebuild_lock` is an `RLock` that serializes first use, eviction, and lease-loss recovery, so a slow
  sandbox build does not block unrelated Sessions.

### Workspace path validation

`validate_session_id` accepts 1 to 64 characters matching `[A-Za-z0-9][A-Za-z0-9_.-]{0,63}`, rejects
`.` and `..`, and rejects any ID containing `..`. `session_volume_subpath` returns
`sessions/<session_id>` for the provider-enforced private subtree.

`_workspace_relative_path` accepts a non-empty POSIX-relative path of at most 1,024 characters, with no
backslash, no NUL, and no control characters. The first segment must be one of `files`, `artifacts`,
`memory`, `skills`, `buffers`, or `sessions`, and no segment may be empty, `.`, or `..`.

`_child_input_path` accepts the absolute `/workspace/...` form the model sees, strips that prefix,
applies the same relative-path validation, then requires the result to start with `files/`, `skills/`,
or `artifacts/`. Child agents therefore cannot copy `memory/`, `buffers/`, or `sessions/` content.

### The remote `Workspace` class

`WORKSPACE_CODE` is a string installed into the sandbox, not executed on the host. It defines
`Workspace` and `WorkspaceDatasetView`. `Workspace.resolve` re-checks the same root and segment rules,
then walks each path component and rejects symbolic links, checks `os.path.commonpath` against
`/workspace`, and rejects non-file targets. Reads and writes are bounded at 25,000,000 bytes.
`Workspace.tree` skips symlinked directories and files, and raises after 5,000 entries. Writes use a
temporary file plus `os.replace`, falling back to a direct write when the FUSE mount does not support
rename.

### `WorkspaceDataset`

A frozen dataclass with four fields: `workspace_path`, `description`, `size_bytes`, and `sha256`. It
implements `dspy.SandboxSerializable`. See
[Workspace datasets](systems--session-and-workspace--workspace-datasets) for the serialization contract and the Flex wrapper.

## What lives where

| State | Location | Survives restart |
| --- | --- | --- |
| Session row, memory summary, Turn history | `fleet_lite_sessions` | Yes |
| Turn intents and outcomes | `fleet_lite_turns` | Yes |
| Memories and review status | `fleet_lite_memories` | Yes |
| Mode, models, selected context descriptor | `fleet_lite_runtime_settings` | Yes |
| Selected replay payloads | `fleet_lite_replay_snapshots` | Yes, until 30-day expiry |
| File bytes, artifacts, skills, buffers | Daytona Volume under `sessions/<id>/` | Yes, provider-managed |
| Shared learned notes | Volume subpath mounted at `/learned` | Yes |
| Runtime objects, engine, lease, in-flight Turn | Process memory | No |

The important consequence: Postgres and the Volume are recovered independently. A restart rebuilds the
runtime from stored settings and reads files from the Volume. It does not restore interpreter
namespaces or an in-flight Turn.

## How the pieces connect

```mermaid
graph TD
    REG[SessionRuntimeRegistry] --> RT[SessionRuntime]
    REG --> CFG[FleetSettings]
    REG --> STORE[Store]
    RT --> SBM[DaytonaSandboxManager]
    RT --> HARN[VolumePostgresHarness]
    RT --> SKM[SkillManager]
    RT --> ENG[AdaptiveFleetEngine]
    HARN --> STORE
    SKM --> SBM
    ENG --> SBM
    SBM --> VOL[(Daytona Volume sessions/id)]
    STORE --> PG[(PostgreSQL fleet_lite_*)]
    RT --> LEASE[Dedicated lease connection]
    LEASE --> PG
    API[api/routes/*.py] --> REG
    API --> RT
    TURN[engine/turn.py] --> RT
```

Construction order inside `_build` is fixed: sandbox manager, harness, runtime object, engine, then
`ensure_session`, then lease acquisition, then stored settings, then the lease monitor. If any step
after lease acquisition fails, `close_lease` runs before the exception propagates.

## Integration points

- API routes get a runtime through `get_runtime` in `src/fleet_rlm/api/deps.py`, which calls
  `registry.get(session_id)`.
- `src/fleet_rlm/api/app.py` creates the registry in lifespan after the Store is initialized and closes
  it before the Store.
- `src/fleet_rlm/engine/turn.py` reads `runtime.context`, `runtime.execution_mode`,
  `runtime.harness`, and `runtime.assert_lease_held()`.
- `src/fleet_rlm/sandbox/manager.py` performs all Volume file operations and owns the Session ID used
  by the harness.
- `src/fleet_rlm/cli.py` and the TUI see this layer only through HTTP.

## Entry points for modification

- Capacity or eviction behavior: `_check_capacity_locked`, `evict`, `_evict_locked`, and
  `max_active_sessions` in `src/fleet_rlm/config.py`.
- Runtime composition: `_build` in `src/fleet_rlm/session.py`.
- Persisted overrides: `settings_for_session` and `runtime_configuration` in
  `src/fleet_rlm/session.py`.
- Path rules: `_workspace_relative_path`, `_child_input_path`, and `validate_session_id` in
  `src/fleet_rlm/workspace.py`. The remote `Workspace.resolve` must stay consistent with them.
- Size limits: `_MAX_FILE_BYTES` in `src/fleet_rlm/api/routes/workspace.py`, `max_upload_bytes` in
  `src/fleet_rlm/config.py`, and the 25,000,000 bounds in `WORKSPACE_CODE`.

## Key source files

| Path | Contents |
| --- | --- |
| `src/fleet_rlm/session.py` | Runtime, registry, lease monitor, settings overlay |
| `src/fleet_rlm/workspace.py` | ID and path validation, remote workspace code, dataset handle |
| `src/fleet_rlm/store/db.py` | Session lease, runtime settings, harness |
| `src/fleet_rlm/api/routes/sessions.py` | Mode, model, context, history, evict routes |
| `src/fleet_rlm/api/routes/workspace.py` | File routes and 25 MB upload limit |
| `src/fleet_rlm/sandbox/manager.py` | Volume operations and workspace transfer |
| `src/fleet_rlm/config.py` | `max_active_sessions`, upload limit, Volume settings |
| `ARCHITECTURE.md` | "State and workspace" section |

## Related

- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Workspace datasets](systems--session-and-workspace--workspace-datasets)
- [Store](systems--store)
- [Schema and migrations](systems--store--schema-and-migrations)
- [Architecture](overview--architecture)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Sandbox lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Workspace file handling](features--workspace-file-handling)
- [Session and Turn primitives](primitives--session-and-turn)
- [Workspace dataset primitive](primitives--workspace-dataset)
- [Data models](reference--data-models)
