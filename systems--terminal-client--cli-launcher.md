# CLI and launcher

Active contributors: Zachary Bensalem

## Purpose

`fleet` is the single entry point for serving the API, opening the terminal
client, running evaluation, compiling a GEPA candidate, and verifying trace
export. `src/fleet_rlm/cli.py` parses arguments and resolves configuration;
`src/fleet_rlm/launcher.py` owns the subprocesses that `fleet cli` may start.
The launcher never starts a service the operator asked to reuse, and it never
leaves an owned process behind after the client exits.

## Command surface

`main` builds an `argparse` tree with five top-level modes.

| Mode | Subcommands | What it does |
| --- | --- | --- |
| `serve` | none | Runs the FastAPI app under uvicorn with `--host` and `--port` |
| `cli` | none | Starts or reuses services, then runs the interactive client |
| `eval` | `dataset`, `run`, `label` | Builds synthetic evaluation datasets, runs them against a live server, or writes gold labels |
| `optimize` | flags from `src/fleet_rlm/optimize/gepa.py` | Runs the GEPA search and validation workflow |
| `trace` | `verify` | Flushes pending export and reads one stored trace back |

`cli` accepts `--url`, `--session`, `--mlflow-port`, `--mlflow-experiment`, and
`--startup-timeout`, plus an optional positional `backend` limited to
`databricks`. `serve` accepts only `--host` and `--port`. Every mode that can
touch traces receives `--mlflow`. Full flag reference: [CLI reference](reference--cli).

### MLflow backend selection

Backend resolution is deliberately narrow:

1. The positional `cli databricks` and `--mlflow` are separate selectors.
2. `cli databricks --mlflow local` is rejected by `parser.error`.
3. Otherwise the backend is the positional value, then `--mlflow`, then
   `local` as the default.
4. `get_settings(backend)` resolves the profile; environment variables may
   override values only inside the selected backend.
5. `--mlflow-port` is rejected unless the backend is local. It becomes an
   explicit `mlflow_local_port` override.
6. `--mlflow-experiment` becomes an explicit `mlflow_<backend>_experiment_name`
   override, so it applies to the active profile only.

`--mlflow env` no longer exists. `env` was a selector, not a backend, and its
removal is why conflicting selectors are now an error instead of a precedence
puzzle.

Configuration errors are rendered as `invalid configuration: field: message`
and exit through `parser.error`, so the operator sees the failing field without
a traceback.

### Standalone command preconditions

`eval`, `trace`, and `optimize` connect to an existing tracking server. When the
target is local, the command refuses to run unless `mlflow_is_healthy` succeeds,
unless the invocation is an approval (`--approve`) that needs no new run. The
error points at `fleet cli` or a separately started MLflow server. `eval run`
additionally calls `verify_api_destination` before creating any work, so the API
must trace into the selected evaluation experiment and, for Databricks, the
evaluation Unity Catalog prefix.

### Loopback guard

`serve` and `cli` reject a non-loopback bind unless
`FLEET_ALLOW_NON_LOOPBACK_BIND=true`. `_is_loopback` accepts `localhost` and any
address for which `ipaddress.ip_address(host).is_loopback` is true; a hostname
that is not an IP literal is not loopback. `cli --url` skips the guard because it
binds nothing.

## Launch planning

```mermaid
stateDiagram-v2
    [*] --> Resolve: fleet cli
    Resolve --> Verify: --url given
    Resolve --> Probe: host:port default
    Probe --> Verify: API healthy
    Probe --> StartAPI: API absent
    Verify --> Reuse: /health metadata matches
    Verify --> Abort: unknown or mismatched destination
    StartAPI --> StartMLflow: local MLflow unhealthy
    StartAPI --> Ready: databricks, or local MLflow healthy
    StartMLflow --> Ready
    Ready --> Client: yield LaunchPlan
    Client --> StopAPI: exit
    StopAPI --> StopMLflow: only if owned
    StopMLflow --> [*]
```

`plan_launch` returns a frozen `LaunchPlan` with the API URL, whether to start the
API, whether to start MLflow, the MLflow URL, data directory, extra API
environment, and operator-facing notes.

- **`--url`** connects to exactly that URL. Nothing is started, and the API is
  still subject to destination verification.
- **Healthy API on the configured port** is reused, but only after
  `verify_api_destination`. This is the compatibility gate: the running server
  must report `status: ok`, a ready MLflow destination with an experiment ID, and
  matching mode, tracking URI, experiment, and trace location. Unknown metadata,
  unready tracing, or any mismatch aborts with a message naming both sides and
  suggesting a different `FLEET_PORT`.
- **Databricks backend** starts only the API, with the Databricks MLflow
  environment supplied to the child process.
- **Local backend with a healthy MLflow** starts only the API and notes the
  reuse. Otherwise both the MLflow server and the API are started.

A launch therefore has four outcomes: reuse everything, start the API only, start
MLflow and the API, or abort because the running server is not the destination
the operator asked for.

## Managed processes

`ManagedProcess` wraps one subprocess:

- It starts `stdin=DEVNULL`, merges stderr into stdout, appends to a log file,
  and calls `start_new_session=True` so the child leads its own process group.
- It injects `MLFLOW_DISABLE_AGENT_HINT=1` and removes inherited
  `MLFLOW_TRACKING_URI`, `MLFLOW_EXPERIMENT_NAME`, and `MLFLOW_EXPERIMENT_ID`.
  The child receives tracking configuration from the plan instead of a stale
  shell environment.
- `wait_ready` polls a health predicate until a timeout. If the process exits
  first, it raises `LaunchError` with the exit code and the log tail rather than
  waiting out the full timeout.
- `stop` sends `SIGTERM` to the process group and falls back to `SIGKILL` after a
  grace period. The `killpg` path is skipped on platforms without it.

### Commands and logs

| Service | Command | Log |
| --- | --- | --- |
| API | `python -m fleet_rlm.cli serve --host H --port P --mlflow MODE` | `.fleet/logs/server.log` |
| MLflow | `python -m mlflow server` with SQLite backend at `<data>/mlflow.db`, artifact root `<data>/artifacts`, bound to `127.0.0.1` | `.fleet/logs/mlflow.log` |

The local MLflow data directory defaults to `.fleet/mlflow` and survives
shutdown. Logs are appended, not truncated, so a failed launch leaves the child's
output for inspection.

## Shutdown order

`running_services` is a context manager. On exit it stops owned processes in
reverse start order: the API first, then MLflow. Stopping the API first lets it
flush pending trace exports before the tracking server it writes to disappears.
Reused services are not in the owned list and keep running.

Cleanup is protected against a second interrupt:

- `SIGINT` and `SIGTERM` are set to `SIG_IGN` for the duration of cleanup when
  running on the main thread, so a second Ctrl-C cannot abandon a half-stopped
  service. The previous handlers are restored in a `finally`.
- `SIGTERM` before cleanup exits with status 143.
- `atexit` registers the same cleanup as a safety net and unregisters it when the
  context manager finishes normally.

An uncaught `KeyboardInterrupt` in `main` becomes `SystemExit(130)` without a
traceback, after cleanup has run. A `LaunchError` prints a single red line and
exits with status 1.

## Entry points for modification

| Change | Where |
| --- | --- |
| Add a CLI flag or mode | `main` in `src/fleet_rlm/cli.py`, then the dispatch block near the end |
| Change backend precedence or validation | The backend-resolution block in `main`, plus `get_settings` in `src/fleet_rlm/config.py` |
| Change reuse rules | `plan_launch` and `verify_api_destination` in `src/fleet_rlm/launcher.py` |
| Change readiness or stop behavior | `ManagedProcess.wait_ready` and `ManagedProcess.stop` |
| Change log locations | `STATE_DIR` and the `_api_process` / `_mlflow_process` constructors |

## Key source files

| File | Lines | Contents |
| --- | --- | --- |
| `src/fleet_rlm/cli.py` | 457 | Parser, backend selection, eval/trace/label handlers, dispatch |
| `src/fleet_rlm/launcher.py` | 290 | `LaunchPlan`, destination verification, `ManagedProcess`, `running_services` |
| `src/fleet_rlm/config.py` | module | `FleetSettings`, backend profiles, explicit overrides |
| `docs/reference/cli.md` | reference | Operator-facing command and behavior reference |
| `tests/lite/test_cli.py` | test suite | Offline argument, backend, and dispatch coverage |
| `tests/lite/test_launcher.py` | test suite | Launch planning, reuse verification, readiness, and shutdown coverage |

## Related

- [Terminal client](systems--terminal-client)
- [TUI and commands](systems--terminal-client--tui-and-commands)
- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
- [CLI reference](reference--cli)
- [Logging](how-to-monitor--logging)
- [SSE streaming](api--sse-streaming)
