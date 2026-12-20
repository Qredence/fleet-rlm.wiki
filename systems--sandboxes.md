# Sandboxes

Active contributors: Zachary Bensalem

## Purpose

Fleet runs all untrusted Python in Daytona v2 sandboxes built from a prebuilt snapshot image. Each Session (UI: thread) binds at most one workspace sandbox so inputs and artifacts persist between turns. The host owns Daytona, model, database, and storage credentials; sandboxes never receive them. The [agent runtime](systems--agent-runtime) drives a synchronous DSPy code interpreter that bridges calls to an asynchronous Daytona process.

## Directory layout

- `backend/src/fleet_rlm/interpreter/` — Daytona client, lifecycle, interpreter, dataset volumes.
- `backend/src/fleet_rlm/interpreter/sandbox.py` — client factory, allocation, preparation, deletion, recovery.
- `backend/src/fleet_rlm/interpreter/code.py` — `DaytonaCodeInterpreter`, guest worker, cell execution, tool transport, deadlines.
- `backend/src/fleet_rlm/interpreter/volumes.py` — Daytona Volume dataset helpers.
- `backend/src/fleet_rlm/interpreter/__init__.py` — re-exports the public boundary.
- `backend/src/fleet_rlm/workspace_files.py` — workspace staging, reconciliation, artifact scanning.
- `backend/snapshot/Dockerfile`, `backend/snapshot/requirements.in`, `backend/snapshot/requirements.lock` — snapshot image build.
- `docs/daytona-v2-migration.md` — staging checks, retries, deletion, recovery.
- `backend/src/fleet_rlm/optimize/offline.py` and `backend/src/fleet_rlm/skill_revision_eval.py` — ephemeral sandbox pools for offline work.

## Key abstractions

| Abstraction | Location | Responsibility |
| --- | --- | --- |
| `make_daytona_client` | `backend/src/fleet_rlm/interpreter/sandbox.py` | Async context manager yielding a configured `AsyncDaytona`; rejects `DAYTONA_V2_API_URL`. |
| `create_sandbox` | `backend/src/fleet_rlm/interpreter/sandbox.py` | Creates a sandbox from `FLEET_DAYTONA_IMAGE`, retries capacity refusals up to 30 s, deletes terminal failures by ID. |
| `_provision_sandbox` | `backend/src/fleet_rlm/interpreter/sandbox.py` | Name-based allocation with cleanup of uncertain creations; used for ephemeral sandboxes. |
| `prepare_sandbox` | `backend/src/fleet_rlm/interpreter/sandbox.py` | Waits for `started`, refreshes detail read, creates `/workspace/files` and `/workspace/artifacts`. |
| `allocate_session_sandbox` | `backend/src/fleet_rlm/interpreter/sandbox.py` | Resumes or creates a named session allocation, reconciling by persisted ID. |
| `reusable_session_sandbox` | `backend/src/fleet_rlm/interpreter/sandbox.py` | Returns an existing started sandbox, prepares starting ones, deletes terminal ones. |
| `ephemeral_sandbox` | `backend/src/fleet_rlm/interpreter/sandbox.py` | One-shot sandbox that is always deleted after use. |
| `DaytonaCodeInterpreter` | `backend/src/fleet_rlm/interpreter/code.py` | Synchronous DSPy interpreter over a live Daytona worker process. |
| `make_interpreter_factory` | `backend/src/fleet_rlm/interpreter/code.py` | Builds per-run interpreters bound to one sandbox and optional dispatch bootstrap. |
| `ensure_dataset_volume` | `backend/src/fleet_rlm/interpreter/volumes.py` | Ensures the managed dataset volume (bucket preferred, disk fallback). |
| `safe_workspace_component` | `backend/src/fleet_rlm/interpreter/sandbox.py` | Validates single path components for workspace and dataset paths. |

## How it works

```mermaid
sequenceDiagram
    participant T as TurnExecution
    participant DB as Postgres sessions
    participant S as sandbox.py
    participant D as Daytona v2
    participant I as DaytonaCodeInterpreter

    T->>DB: reserve_session_sandbox (pending name)
    T->>S: allocate_session_sandbox(name, recovering)
    S->>D: create image, region, lifecycle, network policy
    S->>D: prepare_sandbox (wait started, mkdir dirs)
    T->>DB: rebind_session_sandbox (sandbox_id, clear pending)
    T->>S: hydrate workspace files
    T->>I: make_interpreter_factory(sandbox)
    I->>D: process.start python -u -c worker (cwd /workspace)
    I->>I: execute cells, stream stdout, dispatch host tools
    T->>S: reconcile or reset managed workspace
```

### Snapshot image and settings

`backend/snapshot/Dockerfile` starts from `python:3.13-slim`, installs `uv` and system tools (LibreOffice, Tesseract, Poppler), syncs pinned packages from `backend/snapshot/requirements.lock`, removes and shadows `pip` so sandboxes install packages only with `uv`, copies bundled skills read-only to `/opt/skills`, and creates `/workspace/files` and `/workspace/artifacts`. `backend/snapshot/requirements.in` lists `dspy==3.5.0`, `gmpy2`, `matplotlib`, `mpmath`, `numpy`, `openpyxl`, `pandas`, `pillow`, `pyarrow`, `python-docx`, `python-pptx`, `pypdf`, `scipy`.

Settings use the `FLEET_` prefix (`backend/src/fleet_rlm/config.py`): `FLEET_DAYTONA_API_KEY`, `FLEET_DAYTONA_IMAGE` (default `fleet-rlm-py313-dspy35-v2`), `FLEET_DAYTONA_REGION`, `FLEET_DAYTONA_IDLE_TIMEOUT_MINUTES` (default 15), `FLEET_DAYTONA_MAX_LIFETIME_MINUTES` (default 480), `FLEET_DAYTONA_NETWORK_ALLOW_DOMAINS` (empty by default), `FLEET_DAYTONA_OPTIMIZE_SPOT`, `FLEET_DAYTONA_OTEL_ENABLED`, `FLEET_DAYTONA_EXEC_TIMEOUT_SECONDS` (default 120), and `FLEET_DAYTONA_DATASET_VOLUME` (default `fleet-eval-datasets`, validated nonempty and not `search`). `DAYTONA_API_SERVICE_KEY` is an optional service-key validation alias for `daytona_service_key`. `make_daytona_client` disables the SDK's own OTel spans when a shared MLflow tracer provider would otherwise capture them.

`fleet-rlm sandbox` (`backend/src/fleet_rlm/cli.py`) lays out the Dockerfile and bundled skills, builds or reuses the image `fleet-rlm-<version>`, waits for `ready`, ensures the dataset volume, and smoke-tests `import dspy` in an ephemeral sandbox. The command writes `FLEET_DAYTONA_IMAGE` to the env file.

### Session workspace lifecycle

`backend/src/fleet_rlm/http/turn_workspace.py` implements the binding flow:

1. If the session has `daytona_sandbox_id` and `sandbox_needs_cleanup`, the old sandbox is deleted.
2. Otherwise `reusable_session_sandbox` returns it if `started`, prepares and returns it if starting, or deletes terminal states.
3. If no sandbox exists, `store.reserve_session_sandbox` commits a name derived from the root run (`fleet-<run hex>`) before any provider call. `allocate_session_sandbox` then resumes a pending allocation by name or creates one.
4. After preparation, `store.rebind_session_sandbox` compare-and-swaps the sandbox ID and clears `pending_sandbox_name` only if the binding and owning root are unchanged.
5. `_hydrate_workspace` resets the managed workspace for new sandboxes, or reconciles it for a reused sandbox, then restores committed files from object storage.

Sandboxes are created with labels `{"fleet-runtime": "v2"}`, an idle policy (`on_idle_timeout: delete`), a maximum lifetime policy (`on_timeout: delete`), and `network_policy={"block_all": true, "allow_domains": ...}`. The workspace root is `/workspace`; inputs live in `/workspace/files`, published outputs in `/workspace/artifacts` (`WORKSPACE`, `ARTIFACTS`).

### Interpreter and host tool transport

`DaytonaCodeInterpreter` runs a Python worker in the sandbox with stdin/stdout JSON frames. Calls cross from a DSPy worker thread into the event loop with `asyncio.run_coroutine_threadsafe`. Each cell sends `{kind: execute, token, code, variables, tools, ...}`. The worker emits stdout frames and `call` frames for allowlisted host tools. `_Cell` counts active Python time separately from the wall deadline while a host call is pending, limits concurrent requests to 32 and total requests to 1024, validates request IDs, and cancels the cell on timeout. `_tool_reply` invokes the host tool on a thread if sync, checks the response size against `_MAX_FRAME` (1 MiB), and returns either `value` or an error string. The `INTERPRETER_TOOL` call is rejected so recursive delegation uses `spawn_agent`. A timed-out or broken transport resets the worker (`process.kill_all(tag=...)`), preserving `/workspace` files while clearing in-memory variables; cleanup failure raises `SandboxCleanupError`, which forces the turn to retire the sandbox.

The agent instructions tell the model to work in `/workspace`, use preinstalled packages, install with `uv pip install --system`, and call `SUBMIT` after verification.

### Recovery, reconciliation, and cleanup

- **Pending allocations**: a persisted `pending_sandbox_name` lets a later turn find a sandbox created before a crash. Recovery calls `daytona.v2.find_by_name(name, region=...)`, confirms by ID, and deletes terminal matches before recreating.
- **Uncertain creates**: `_provision_sandbox` searches by name after timeouts or connection errors and deletes any match.
- **Turn retirement**: `TurnExecution` sets `sandbox_for_cleanup` on cancellation before hydration, timeout, or cleanup errors; the finally block deletes the VM. Ordinary completed turns keep the binding for reuse.
- **Session deletion**: `release_deleting_session` deletes the bound sandbox and pending name before objects and the row; stale sessions are retried by `fleet-rlm resume-session-deletes` (`backend/src/fleet_rlm/maintenance.py`).
- **Warm browsing**: `/api/sessions/{id}/files` uses `get_running_sandbox` only for a started sandbox; otherwise it reads durable storage.

### Dataset volumes

`backend/src/fleet_rlm/interpreter/volumes.py` manages the legacy Daytona Volume store for datasets at `/mnt/datasets`. `ensure_dataset_volume` caches `(volume_id, type)` by name, preferring a `bucket` volume and falling back to `disk` on permission or unsupported errors. Reads use a short-lived helper sandbox with a read-only mount (retrying without read-only if unsupported); bucket helpers are deleted after each operation, disk helpers are reused under a lock and reaped after 120 s idle. `close_dataset_volume_helpers` runs on shutdown and after optimization workers (`backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/opt_runner/supervisor.py`). Dataset paths are validated component by component.

### Offline sandboxes

`backend/src/fleet_rlm/optimize/offline.py` creates an `_ephemeral_daytona_pool` of one to four spot-configurable sandboxes via `ephemeral_sandbox` and always deletes them; `backend/src/fleet_rlm/skill_revision_eval.py` runs its probes in one ephemeral sandbox. The [optimization page](systems--optimization) covers these jobs.

## Integration points

- [Agent runtime](systems--agent-runtime): the DSPy `RLM` receives the interpreter factory and executes cells in the sandbox.
- [Persistence](systems--persistence): `sessions` stores `daytona_sandbox_id`, `pending_sandbox_name`, and `sandbox_needs_cleanup`.
- [Workspace files](features--workspace-files): hydration, reconciliation, and artifact publication over the sandbox filesystem.
- [Project workspaces](features--project-workspaces): selected project files are verified in Daytona before the model sees them.
- [Configuration](reference--configuration): `FLEET_DAYTONA_*` settings.
- `docs/daytona-v2-migration.md`: staging smoke tests, rollout gates, and deletion verification.

## Key source files

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/interpreter/sandbox.py` | Client factory, create/prepare/delete, session allocation, recovery, path validation. |
| `backend/src/fleet_rlm/interpreter/code.py` | Guest worker, interpreter lifecycle, cells, tool RPC, deadlines. |
| `backend/src/fleet_rlm/interpreter/volumes.py` | Dataset volume management and helper sandboxes. |
| `backend/src/fleet_rlm/interpreter/__init__.py` | Package boundary and error re-exports. |
| `backend/src/fleet_rlm/http/turn_workspace.py` | Session binding, hydration, artifact staging. |
| `backend/src/fleet_rlm/http/turn.py` | Sandbox acquisition, interpreter factory, cleanup. |
| `backend/src/fleet_rlm/http/workspace.py` | Warm sandbox file browsing and session deletion. |
| `backend/src/fleet_rlm/workspace_files.py` | Workspace reset, reconciliation, file transfers. |
| `backend/src/fleet_rlm/db/sessions.py` | `reserve_session_sandbox`, `rebind_session_sandbox`. |
| `backend/snapshot/Dockerfile` | Snapshot image definition. |
| `backend/snapshot/requirements.in` | Pinned sandbox Python packages. |
| `backend/src/fleet_rlm/cli.py` | `sandbox` image build and smoke test. |
| `backend/src/fleet_rlm/optimize/offline.py` | Ephemeral sandbox pool for rollouts. |
| `backend/src/fleet_rlm/skill_revision_eval.py` | Ephemeral sandbox for skill revision probes. |

## Entry points for modification

- Change startup, lifecycle, or deletion in `backend/src/fleet_rlm/interpreter/sandbox.py`; check `backend/src/fleet_rlm/http/turn_workspace.py` and `backend/src/fleet_rlm/http/dependencies.py`.
- Change cell transport, tool RPC, or timeout behavior in `backend/src/fleet_rlm/interpreter/code.py`; the guest worker is the `_WORKER` string in that file.
- Change sandbox packages or system tools in `backend/snapshot/requirements.in` and `backend/snapshot/Dockerfile`, then rebuild with `fleet-rlm sandbox`.
- Change dataset storage behavior in `backend/src/fleet_rlm/interpreter/volumes.py` and its callers in `backend/src/fleet_rlm/opt_runner/`.
