# MLflow tracing

Active contributors: Zachary BENSALEM, Zochory

## Purpose

Fleet RLM emits Databricks-compatible MLflow traces as engineering observability: a `fleet_turn` root span per live Turn with bounded, sanitized inputs and outputs, plus standard DSPy autolog spans underneath. The guarantee that shapes everything is simple: tracing is fail-soft and must never change a Turn's outcome. If MLflow is missing, the tracking server is down, or policy disables it, the Turn runs identically without traces. Implementation ownership detail lives in [Observability](systems--observability).

## How it works

Three modules split responsibility, all under `src/fleet_rlm/observability/`:

- `mlflow_runtime.py`: `MLflowRuntime`, owned by the FastAPI lifespan, holds an explicit state machine (`inactive → starting → active | unavailable → closed`). Startup runs `configure_tracing` off the event loop via `asyncio.to_thread`; shutdown flushes async logging only after a successful start. There is no sticky process-global "configured" flag.
- `tracing.py`: configuration and sanitization. `configure_tracing(settings)` reads the selected TOML profile's `mlflow.*` block, probes reachability, sets the experiment, pins the sampler, installs the span sanitizer, and enables `mlflow.dspy.autolog(log_traces=True)`. Only on success does it flip the `is_tracing_active()` gate.
- `turn_tracing.py`: per-Turn spans. `turn_trace(session_id, run_id, enabled=..., expose_trace_id=...)` opens the `fleet_turn` root span and yields a `TraceHandle`; `turn_phase_span` records bounded nested phases. When no root trace is active these are no-ops that never import MLflow, so tracing-disabled turns carry zero MLflow footprint.

### Destinations per profile

Policy chooses the destination in `config/fleet.toml`:

- Local server: `tracking_uri = "http://127.0.0.1:5001"` with a plain `experiment_name` (`daytona`, `daytona-recursive` profiles). Before binding the URI, `tracing.py` probes the HTTP endpoint with a 0.5s socket connect; a dead server disables tracing instead of sending later Turn spans into MLflow's HTTP retry loop.
- Managed Databricks: `tracking_uri = "databricks"` (`daytona-managed`). The experiment name and Unity Catalog trace location come from env vars named by policy: `FLEET_MLFLOW_EXPERIMENT_NAME`, `FLEET_MLFLOW_TRACE_CATALOG`, `FLEET_MLFLOW_TRACE_SCHEMA`, `FLEET_MLFLOW_TRACE_TABLE_PREFIX`, `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID`. Databricks auth stays on `DATABRICKS_HOST`/`DATABRICKS_TOKEN` or the databricks-cli keyring. A preflight check compares an existing experiment's linked trace location against policy and raises `FleetConfigurationError` on mismatch, one of the only hard failures in the tracing path.

### Failure modes are soft by construction

The global `is_tracing_active()` gate exists so that policy-requested tracing combined with a dead backend does not starve claim heartbeats: `turn_trace` checks it and yields a no-op handle instead of opening spans. The sampler is set from policy (`trace_sampling_ratio`, default 1.0) into `MLFLOW_TRACE_SAMPLING_RATIO` at configure time so an ambient variable cannot change effective trace volume. Async logging (`mlflow_async_logging`, MLflow 3.15) keeps trace export off the Turn critical path, and `flush_tracing` runs at lifespan close.

### Sanitization and traceId exposure

A span processor (`_sanitize_mlflow_span` in `tracing.py`) bounds every exported span: keys whose normalized name contains a credential word (`api_key`, `token`, `secret`, …) are redacted, nesting is bounded at depth 8, strings are passed through `rlm/sanitize.py` and capped at `trace_content_max_chars` (default 10000, clamped 256–50000), and operational keys get a tighter 256-char bound. Provider exceptions are deliberately never passed to span teardown because their messages can contain prompts or gateway bodies.

When `expose_trace_id` is on (the shipped default), the root span's request id surfaces to the operator as `traceId` on the existing `start` and `finish` SSE chunks (`messageMetadata` in `src/fleet_rlm/api/sse.py`), never as a new RuntimeEvent kind. The TUI can show it in status, and `api/ui_message.py` persists it as durable assistant metadata. Runtime Events are intentionally not mirrored as MLflow spans; the product evidence stream stays RuntimeEvents → SSE → TUI, and traces stay engineering-side. Turn failures mark the trace `ERROR` via `mlflow.update_current_trace` without touching the Turn result.

`scripts/validate_mlflow_tracing.py` is the standalone smoke path: it loads `.env` with `override=False`, resolves the selected policy, and emits and validates one GenAI trace against the local or managed destination.

```mermaid
graph LR
    lifespan["FastAPI lifespan"] --> runtime["MLflowRuntime (mlflow_runtime.py)"]
    runtime --> config["configure_tracing (tracing.py)"]
    config --> probe["0.5s reachability probe / UC preflight"]
    config --> autolog["mlflow.dspy.autolog + span sanitizer"]
    turn["chat turn execution"] --> span["turn_trace fleet_turn root span (turn_tracing.py)"]
    span --> phases["turn_phase_span phases"]
    span --> sse["traceId on SSE messageMetadata (api/sse.py)"]
    span --> tui["TUI status + durable metadata"]
```

## Integration points

- Policy: the `mlflow` block of the selected profile in `config/fleet.toml`; see [Profiles and policy](features--profiles-and-policy).
- Turn pipeline: `turn_tracing.turn_trace` wraps live Turn execution and annotates sanitized request/response previews through `annotate_trace_io`.
- SSE/TUI: optional `traceId` on `start`/`finish` chunks; see [Runtime events](primitives--runtime-events).
- Benchmarks: `daytona-bench*` profiles set `tracing_enabled = false` so benchmark runs stay traceless.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability/mlflow_runtime.py` | Lifespan-owned startup state machine and flush |
| `src/fleet_rlm/observability/tracing.py` | Configuration, destination selection, sampler pinning, span sanitization |
| `src/fleet_rlm/observability/turn_tracing.py` | `turn_trace`, `turn_phase_span`, `TraceHandle`, sanitized annotation |
| `src/fleet_rlm/observability/failure_diagnostics.py` | Sanitized failure categories for traces and errors |
| `src/fleet_rlm/api/sse.py` | Optional `traceId` projection onto SSE metadata |
| `scripts/validate_mlflow_tracing.py` | Manual end-to-end trace validation against the selected policy |
