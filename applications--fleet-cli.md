# Fleet CLI
Active contributors: Zachary BENSALEM

The CLI in
`src/fleet_rlm/cli/main.py`
provides the `fleet` and `fleet-rlm` console entrypoints declared in
`pyproject.toml`. It is a thin launcher around Uvicorn, the local pi-tui
supervisor, and the opt-in Daytona doctor.

## Commands

| Command | Behavior |
| --- | --- |
| `uv run fleet web` | Serve the configured FastAPI backend |
| `uv run fleet cli` | Start the Daytona backend and pi-tui together |
| `uv run fleet doctor daytona` | Run disposable Daytona, database, mount, and interpreter diagnostics |
| `uv run fleet-rlm serve-api` | Serve the FastAPI backend through the single-command launcher |

Serve commands accept `--host`, `--port`, `--reload`, and
`--allow-non-loopback-bind`. The default host is `127.0.0.1` and the default
port is `8000`. `require_safe_bind_host()` rejects wildcard or remote hosts
unless the explicit opt-in is supplied because the local API has no caller
authentication.

The `fleet cli` command also accepts remaining arguments for the TUI. A
leading `--` separator is removed before those arguments are passed to
`pnpm start --`.

## Supervisor lifecycle

`src/fleet_rlm/cli/supervisor.py`
owns the combined development process:

1. Locate `tools/fleet-tui`, `pnpm`, and Node.js 22.19 or newer.
2. Validate the requested port and load the selected TOML policy.
3. For Daytona, run database compatibility preflight with a bounded timeout.
4. Create `.fleet_rlm/logs/` and timestamp the backend log path.
5. Optionally reuse a compatible loopback MLflow server, or start one on
   `127.0.0.1:5001` with its own log and local store.
6. Start Uvicorn as a new process group and poll `/openapi.json` until the
   backend is ready.
7. Start the TUI with the computed API URL.
8. Monitor both children. A backend failure, TUI failure, startup timeout, or
   signal enters the bounded shutdown path.

The supervisor removes ambient `FLEET_CONFIG_PROFILE` and
`FLEET_RUN_ENVIRONMENT` from the backend child environment. The backend
resolves the committed policy itself, so the launcher does not silently pin an
ambient profile.

```mermaid
flowchart TD
    S[supervise] --> P[validate prerequisites and policy]
    P --> M[optional local MLflow]
    M --> B[start backend process group]
    B --> H[poll /openapi.json]
    H --> T[start pi-tui]
    T --> W[monitor children and signals]
    W --> X[stop TUI and backend groups]
    X --> M2[stop owned MLflow process]
```

## Logs and process lifecycle

Backend output is redirected to
`.fleet_rlm/logs/backend-<UTC timestamp>.log`; `latest.log` is a symlink to the
current backend log. If the supervisor owns MLflow, it writes
`mlflow-<UTC timestamp>.log` and maintains `mlflow-latest.log`. The TUI is
started in its own process group and writes its terminal output normally.

The backend and TUI are launched with `start_new_session=True`. On shutdown,
`_stop_process_group()` sends SIGTERM to each owned group, waits up to five
seconds, then sends SIGKILL if necessary. The same cleanup runs when the TUI
exits, the backend exits, startup fails, or the supervisor receives SIGHUP,
SIGTERM, or SIGINT. A normal Ctrl-C (SIGINT) returns; other received signals
produce the conventional `128 + signal` exit status.

The supervisor does not delete the log directory. Logs remain available for
diagnosing startup and readiness failures. The local MLflow context creates its
data directories under the configured data root and only stops a server
process that it started itself.

## Daytona doctor

`src/fleet_rlm/daytona/diagnostics.py`
implements a credentialed, opt-in diagnostic with sanitized display results.
It checks settings, database compatibility, Daytona authentication and Volume
access, the configured Root LM action contract, a disposable scoped Sandbox
mount, and interpreter execution. The disposable Sandbox receives the
`fleet-daytona-doctor` purpose label and is deleted in the cleanup phase.

`fleet doctor daytona` prints one `[ok]` or `[failed]` line per step and then
prints an action for each failure category. Failure text is a closed message:
the CLI does not print provider credentials, raw exceptions, or interpreter
internals. Missing or invalid required settings fail before the provider
diagnostic starts.

## Key source files

| Role | Full repository-root path |
| --- | --- |
| `fleet` and `fleet-rlm` parsers | `src/fleet_rlm/cli/main.py` |
| Safe bind policy | `src/fleet_rlm/cli/bind_safety.py` |
| Backend/TUI and MLflow supervision | `src/fleet_rlm/cli/supervisor.py` |
| Daytona diagnostic workflow | `src/fleet_rlm/daytona/diagnostics.py` |
| ASGI module launched by Uvicorn | `src/fleet_rlm/main.py` |
| TUI package launched by `pnpm start` | `tools/fleet-tui/` |

For the backend's application lifecycle, see
[Backend service](applications--backend-service). For terminal behavior, see
[Fleet TUI](fleet-tui/index.md).
