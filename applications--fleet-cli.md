# Fleet CLI
Active contributors: Zachary BENSALEM


The `fleet` CLI is the thin launcher for the backend-backed pi-tui development client. It starts the FastAPI backend in its own process group, waits for readiness, runs the terminal client in the foreground, and stops the backend when the client exits. It also owns the opt-in Daytona doctor probe and the loopback bind safety check.

## Purpose

`fleet` and `fleet-rlm` are the operator-facing entry points to Fleet RLM. `fleet cli` runs the whole local loop (backend plus pi-tui); `fleet web` and `fleet-rlm serve-api` run the backend only; `fleet doctor daytona` is a disposable provider/mount/interpreter check. The CLI has no caller authentication, so it refuses to bind to a non-loopback address unless the operator passes `--allow-non-loopback-bind` explicitly.

## Directory layout

```
src/fleet_rlm/cli/
├── main.py          # fleet_main and fleet_rlm_main entry points, argparse, doctor dispatch
├── supervisor.py    # process supervision: backend + pi-tui, MLflow, logs, shutdown
└── bind_safety.py   # loopback bind host validation
```

Entry points are registered in `pyproject.toml` under `[project.scripts]`: `fleet = "fleet_rlm.cli.main:fleet_main"` and `fleet-rlm = "fleet_rlm.cli.main:fleet_rlm_main"`.

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| CLI entry point | `src/fleet_rlm/cli/main.py` | Parses subcommands and dispatches to serve, supervise, or doctor. |
| Supervisor | `src/fleet_rlm/cli/supervisor.py` | Starts the backend and pi-tui, waits for readiness, manages logs and shutdown. |
| Bind safety | `src/fleet_rlm/cli/bind_safety.py` | Rejects unauthenticated non-loopback binds unless explicitly opted in. |
| Daytona doctor | `src/fleet_rlm/daytona/diagnostics.py` | Runs the `run_daytona_doctor` steps. |

## How it works

`fleet_main` and `fleet_rlm_main` route to `_run`, which validates the bind host first. For `cli`, it forwards anything after `--` to pi-tui, then calls `supervise()` in `src/fleet_rlm/cli/supervisor.py`.

```mermaid
flowchart TD
    A[uv run fleet cli] --> B[main.py _run]
    B --> C[require_safe_bind_host]
    C --> D[validate prerequisites: TUI, pnpm, Node >= 22.19]
    D --> E[require_available_port]
    E --> F[selected_runtime_policy: run_environment must match]
    F --> G[validate Daytona database at Alembic head]
    G --> H[start MLflow server when profile enables it]
    H --> I[start backend via uvicorn fleet_rlm.main:app]
    I --> J[wait for /openapi.json readiness]
    J --> K[start pi-tui via pnpm start]
    K --> L{pi-tui exits or signal}
    L --> M[stop pi-tui, then backend]
```

Supervisor details in `src/fleet_rlm/cli/supervisor.py`:

- `_selected_runtime_policy()` loads runtime settings once and requires the selected profile's run environment to match the command. A mismatch fails before database preflight, MLflow startup, or backend spawning.
- `_validate_daytona_database()` checks the configured database is compatible at the canonical Alembic head with a 30-second timeout. It never applies migrations; recover with `uv run python scripts/db_init.py`.
- `_local_mlflow_server()` reuses an already-running loopback MLflow server on `127.0.0.1:5001` only when `GET /version` matches the installed version; otherwise it supervises a new one-worker server with SQLite metadata under `.fleet_rlm/mlflow/mlflow.db` and artifacts under `.fleet_rlm/mlflow/artifacts`. It never stops a reused process.
- `_run_backend_and_tui()` starts the backend in its own process group, waits up to 150 seconds for `/openapi.json` readiness, then launches pi-tui. When pi-tui exits or a signal arrives, it stops the TUI group then the backend group, escalating from `SIGTERM` to `SIGKILL` after five seconds.
- The backend child env strips `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` so the committed TOML policy resolves itself, without an ambient override.

Backend and owned MLflow output go to timestamped files under `.fleet_rlm/logs/`; `latest.log` and `mlflow-latest.log` point at the active logs.

## Commands

```bash
uv run fleet cli [--host 127.0.0.1] [--port 8000] [--reload] [--allow-non-loopback-bind] [-- <pi-tui args>]
uv run fleet web [--host 127.0.0.1] [--port 8000] [--reload] [--allow-non-loopback-bind]
uv run fleet-rlm serve-api [--host 127.0.0.1] [--port 8000] [--reload] [--allow-non-loopback-bind]
uv run fleet doctor daytona
```

Terminal options are forwarded after `--`:

```bash
uv run fleet cli -- --session <session-uuid>
uv run fleet cli -- artifact <artifact-uuid> --output ./result.bin
```

Artifact mode downloads content, checks length and SHA-256, fsyncs a temporary file, and atomically renames it; it does not start the interactive screen.

`fleet web` and `fleet-rlm serve-api` are backend-only and use the profile selected by `[config] default_profile`. The standalone `pnpm --dir tools/fleet-tui start -- [options]` connects pi-tui to an already-running API.

## Integration points

- **Backend**: `supervise()` launches `uvicorn fleet_rlm.main:app`; see the [backend service](applications--backend-service) page.
- **Client**: `supervise()` launches the [pi-tui client](fleet-tui/index.md) via `pnpm start -- --api-url <url>`, forwarding terminal args.
- **Persistence**: `_validate_daytona_database()` uses `ensure_database_compatible` from `src/fleet_rlm/persistence/database.py`.
- **Diagnostics**: `fleet doctor daytona` calls `run_daytona_doctor` in `src/fleet_rlm/daytona/diagnostics.py`, which creates one uniquely labelled disposable Sandbox, deletes it in `finally`, and prints bounded categories plus corrective actions.
- **Configuration**: settings come from `src/fleet_rlm/config.py`; the selected profile must have run environment `daytona`.

## Entry points for modification

- Add a subcommand or flag in `src/fleet_rlm/cli/main.py`.
- Change supervision, readiness, MLflow, or shutdown behavior in `src/fleet_rlm/cli/supervisor.py`.
- Change bind-host policy in `src/fleet_rlm/cli/bind_safety.py`.
- Change doctor steps or corrective-action text in `src/fleet_rlm/cli/main.py` and `src/fleet_rlm/daytona/diagnostics.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/cli/main.py` | Entry points, argparse, doctor dispatch. |
| `src/fleet_rlm/cli/supervisor.py` | Backend + pi-tui supervision, MLflow, logs, shutdown. |
| `src/fleet_rlm/cli/bind_safety.py` | Loopback bind validation. |
| `src/fleet_rlm/daytona/diagnostics.py` | Daytona doctor implementation. |
| `docs/reference/cli.md` | CLI reference for commands and behavior. |

## Requirements

- Node.js 22.19+ and `pnpm` (checked before the backend starts).
- A selected profile whose run environment is `daytona`; anything else fails before runtime services start.
- An unused port, the installed TUI workspace under `tools/fleet-tui/`, and a database reachable at the canonical Alembic head.
