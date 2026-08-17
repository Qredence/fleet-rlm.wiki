# Fleet CLI

Active contributors: Zachary BENSALEM, Test User

## Purpose

The Fleet CLI is the operator entry point for the local stack. Two console scripts in `pyproject.toml` `[project.scripts]` map to entry functions in `src/fleet_rlm/cli/main.py`: `fleet` → `fleet_main`, and `fleet-rlm` → `fleet_rlm_main` (the single-command `serve-api` form). The CLI covers three jobs: serving the [backend service](applications--backend-service) directly under uvicorn (`fleet web`, `fleet-rlm serve-api`), supervising the backend together with the pi-tui terminal client (`fleet cli`), and running the opt-in disposable Daytona probe (`fleet doctor daytona`).

## Directory layout

```
src/fleet_rlm/cli/
├── __init__.py
├── main.py         # argparse parsers, fleet_main / fleet_rlm_main, doctor dispatch
├── supervisor.py   # backend + pi-tui process supervision, MLflow sidecar, log files
└── bind_safety.py  # loopback-only bind guard for the unauthenticated API
```

## Key abstractions

| Type/function | File | Description |
| --- | --- | --- |
| `fleet_main` | `src/fleet_rlm/cli/main.py` | `fleet` entry point: `web`, `cli`, `doctor` subcommands |
| `fleet_rlm_main` | `src/fleet_rlm/cli/main.py` | `fleet-rlm serve-api` bare-server entry point |
| `_run_doctor()` | `src/fleet_rlm/cli/main.py` | Loads settings, runs Daytona diagnostics, prints step results + actions |
| `supervise()` | `src/fleet_rlm/cli/supervisor.py` | Starts backend uvicorn child, waits for readiness, then starts pi-tui |
| `SupervisorError` | `src/fleet_rlm/cli/supervisor.py` | User-actionable supervision failure type |
| `_local_mlflow_server()` | `src/fleet_rlm/cli/supervisor.py` | Reuses or starts the loopback MLflow tracking server when policy enables it |
| `require_safe_bind_host()` | `src/fleet_rlm/cli/bind_safety.py` | Rejects non-loopback binds without `--allow-non-loopback-bind` |
| `run_daytona_doctor()` | `src/fleet_rlm/daytona/diagnostics.py` | The actual Daytona probe steps the CLI prints |

## How it works

Every serve command parses `--host` (default `127.0.0.1`), `--port` (default `8000`), `--reload`, and `--allow-non-loopback-bind`. Before doing anything else, `require_safe_bind_host` refuses non-loopback binds unless the operator opts in explicitly, because the local BYOK API has no caller authentication. `fleet web` and `fleet-rlm serve-api` then run `uvicorn.run("fleet_rlm.main:app", ...)` and the backend resolves its own TOML policy; the CLI strips ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` from the child environment so the committed profile in `config/fleet.toml` always wins.

`fleet cli` takes the supervisor path. It validates `tools/fleet-tui/` exists, requires pnpm and Node 22.19+, checks the port is free, loads runtime settings and requires the selected profile's run environment to be `daytona`, then runs a database compatibility preflight (30s timeout, because cold Lakebase connects are slow). It starts the uvicorn child as its own process group, polls `/openapi.json` for up to 150s (bounded to allow slow startup recovery), and only then spawns `pnpm start -- --api-url http://127.0.0.1:<port> ...` for the TUI. SIGINT/SIGTERM/SIGHUP request shutdown; children get SIGTERM with a 5s escalated SIGKILL fallback. Any extra arguments after `--` pass through to the TUI, so a session is resumed with `uv run fleet cli -- --session <uuid>`. Supervised backend stdout goes to timestamped logs under `.fleet_rlm/logs/` with a `latest.log` symlink, and an MLflow sidecar (port 5001, version-pinned) starts first when policy enables tracing.

```mermaid
graph TD
    fleetcli["fleet cli"] --> bind["bind_safety loopback check"]
    bind --> preflight["validate TUI workspace, pnpm, Node, port, DB preflight"]
    preflight --> mlflow["optional MLflow sidecar :5001"]
    mlflow --> backend["uvicorn child: fleet_rlm.main:app :8000"]
    backend --> ready["poll /openapi.json (150s budget)"]
    ready --> tui["pnpm start -- --api-url ... (pi-tui)"]
    tui --> signals["SIGINT -> stop both process groups"]
    backend -.logs.-> logs[".fleet_rlm/logs/backend-*.log + latest.log"]
```

`fleet doctor daytona` is a separate dispatch: it loads settings, prints a redacted policy summary, runs `run_daytona_doctor()` from `src/fleet_rlm/daytona/diagnostics.py` against a disposable Sandbox, prints `[ok]`/`[failed]` per step, then maps failure categories to concrete actions (verify `FLEET_DAYTONA_API_KEY`, upgrade the database to Alembic head, and so on).

## Integration points

- [Backend service](applications--backend-service): the process the CLI launches.
- [Terminal client](fleet-tui/index.md): the supervised pi-tui process and its `--session`/`--api-url` flags.
- [TOML policy and settings](systems--configuration): why ambient profile overrides are stripped.
- [Daytona runtime](systems--daytona-runtime): what doctor probes.

## Entry points for modification

- New subcommand: extend `_fleet_parser()` in `src/fleet_rlm/cli/main.py`.
- Startup sequencing or readiness budgets: `src/fleet_rlm/cli/supervisor.py`.
- Bind exposure policy: `src/fleet_rlm/cli/bind_safety.py`. Do not weaken it without an explicit product decision.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/cli/main.py` | Parsers, entry points, uvicorn launch, doctor dispatch |
| `src/fleet_rlm/cli/supervisor.py` | Backend + TUI supervision, MLflow sidecar, logs |
| `src/fleet_rlm/cli/bind_safety.py` | Loopback bind enforcement |
| `src/fleet_rlm/daytona/diagnostics.py` | `run_daytona_doctor()` probe implementation |
| `pyproject.toml` | `[project.scripts]` wiring for `fleet` and `fleet-rlm` |
| `.fleet_rlm/logs/` | Timestamped supervised backend/MLflow logs plus `latest.log` symlink |
