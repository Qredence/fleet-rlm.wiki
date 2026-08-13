# How to monitor
Active contributors: Zachary BENSALEM


Monitoring fleet-rlm today means two things: reading the supervised backend logs under `.fleet_rlm/logs/`, and reading fail-soft Databricks-backed MLflow traces. There is no metrics or alerting infrastructure beyond CI. No dashboards, no SLOs, no pager. This page is the operator guide to what exists and how to use it, and it is honest about what does not exist.

## Purpose

A running backend writes process logs through the supervised `fleet cli`, and live Turns may write sanitized MLflow traces. Both are engineering observability: tracing is policy-controlled and must never change a Turn outcome. The goal is to let an operator answer three questions: is the process up, did a specific Turn succeed or fail, and can a returned `traceId` be correlated back to a trace in the tracking backend.

## How it works

```mermaid
flowchart TD
    SUP[supervised fleet cli] --> APP[uvicorn fleet_rlm.main:app]
    SUP --> MLF[mlflow server --host 127.0.0.1]
    APP --> APP_LOG[.fleet_rlm/logs/latest.log]
    MLF --> MLF_LOG[.fleet_rlm/logs/mlflow-latest.log]
    APP --> POLICY[selected TOML profile mlflow]
    POLICY -->|interactive| LOCAL[tracking_uri http://127.0.0.1:5001]
    POLICY -->|managed| DBRX[tracking_uri databricks]
    POLICY --> TURN[turn_trace fleet_turn root span per live Turn]
    TURN --> TRACEID[traceId on SSE messageMetadata / TUI status]
    TRACEID --> VAL[scripts/validate_mlflow_tracing.py]
```

The supervisor starts the backend as `uvicorn fleet_rlm.main:app` and, when the selected profile enables tracing, a local `mlflow server` as a subprocess. Backend logs go to `latest.log` and the MLflow server log to `mlflow-latest.log`, both under `.fleet_rlm/logs/`.

## Key details

- Log locations: `.fleet_rlm/logs/latest.log` for the backend, `.fleet_rlm/logs/mlflow-latest.log` for the local MLflow server, both managed by the supervised `fleet cli`.
- Tracing destination is profile-selected. Interactive profiles (for example `daytona`) set `tracking_uri = "http://127.0.0.1:5001"` for the supervised local server. Managed profiles (`daytona-managed`) set `tracking_uri = "databricks"` and write traces to the Databricks experiment. Benchmark profiles disable tracing.
- Tracing is fail-soft and policy-controlled via `FLEET_MLFLOW_*` settings and the `[mlflow]` TOML table: `tracing_enabled`, `tracking_uri`, `experiment_name`, `expose_trace_id`, `async_logging`, `trace_sampling_ratio`, `trace_content_max_chars`, and Unity Catalog `trace_catalog`/`trace_schema`/`trace_table_prefix`.
- Each live Turn opens a `fleet_turn` root span (`src/fleet_rlm/observability/turn_tracing.py`). When `expose_trace_id` is on, the `traceId` may appear as optional `messageMetadata` on existing SSE `start`/`finish` chunks, in the TUI status, and in durable assistant UI metadata.
- Tracing never changes Turn outcomes. If MLflow or the tracking backend is unavailable, the backend continues without traces, and Turn spans are not opened into MLflow's HTTP retry loop.
- Databricks auth stays on `DATABRICKS_HOST`/`DATABRICKS_TOKEN` or databricks-cli, outside FLEET secrets. The bundle target is declared in `databricks.yml`.
- Verification: `scripts/validate_mlflow_tracing.py` emits one trace using the selected policy and validates that the trace state is `OK`, has a root span, has request and response previews, and has no error spans. `scripts/deployment_observability.py` writes release observability summaries and optional PostHog deploy markers from the release workflow.
- What does not exist: no metrics dashboards, no SLOs, no alerting beyond CI and the MLflow traces themselves. Logging and tracing are the only monitoring content in the system today.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/cli/supervisor.py` | Starts backend + local MLflow server, writes `latest.log` and `mlflow-latest.log`. |
| `src/fleet_rlm/observability/mlflow_runtime.py` | Lifespan-owned MLflow startup state and flush. |
| `src/fleet_rlm/observability/tracing.py` | Tracing configuration, sanitization, content bounds. |
| `src/fleet_rlm/observability/turn_tracing.py` | `fleet_turn` root span and `traceId` exposure. |
| `src/fleet_rlm/config.py` | `FLEET_MLFLOW_*` settings and `[mlflow]` policy resolution. |
| `config/fleet.toml` | Profile `mlflow` tables (interactive, managed, benchmark). |
| `scripts/validate_mlflow_tracing.py` | Emit and validate one MLflow GenAI trace. |
| `scripts/deployment_observability.py` | Release observability summaries and PostHog markers. |
| `databricks.yml` | Databricks bundle target for managed tracing. |

The tracing internals (sanitization, spans, content bounds) are described in [Observability](systems--observability) and [MLflow tracing](features--mlflow-tracing). The debug and release observability markers are run from the [Deployment](deployment) workflow.
