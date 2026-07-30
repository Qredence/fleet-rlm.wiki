# How to monitor

Monitor fleet-rlm through three channels: host logs from `configure_logging()`, optional fail-soft MLflow tracing with a `fleet_turn` root span per Turn, and structured failure diagnostics on the public SSE stream. There is no alerting or metrics infrastructure in the repo today; monitoring is logs, traces, and the doctor and validation scripts.

Use this alongside [Systems: Observability](systems--observability) for tracing internals and [Features: MLflow tracing](features--mlflow-tracing) for the operator-facing view.

## Logging

`configure_logging()` in `src/fleet_rlm/config.py` sets both the `fleet_rlm` and `dspy` loggers from the selected profile's `[defaults.logging] level` (INFO in the committed `config/fleet.toml`). Log destinations:

- `fleet web` and `fleet-rlm serve-api` log to the terminal that started them.
- `fleet cli` and `fleet deno` supervise the backend and write its logs under `.fleet_rlm/logs/`.
- On failure, provider errors reach logs with internal detail, while API clients receive only the closed messages described in [Security](security); tracing code never logs credential values.

Product evidence stays on the product path: RuntimeEvents stream over SSE to the TUI timeline, separate from engineering tracing. `dspy.RLM(verbose=…)` output is host-logger-only and is not an operator channel.

## MLflow tracing

Tracing is engineering observability only and must never change a Turn outcome. Enable it in the active profile's `[profiles.<name>.mlflow]` table:

- `tracing_enabled` is the master gate; when false or when setup fails, `configure_tracing()` in `src/fleet_rlm/observability/tracing.py` logs and continues without traces.
- `tracking_uri = "http://127.0.0.1:5001"` (committed `daytona` profile) targets a local MLflow server with experiment `fleet-rlm`. Startup probes the endpoint with a 500 ms socket check and skips MLflow's retry loop when it is absent, so app startup stays bounded.
- `tracking_uri = "databricks"` (committed `daytona-managed` profile) targets managed MLflow and additionally requires `FLEET_MLFLOW_EXPERIMENT_NAME`, `FLEET_MLFLOW_TRACE_CATALOG`, `FLEET_MLFLOW_TRACE_SCHEMA`, `FLEET_MLFLOW_TRACE_TABLE_PREFIX`, and `FLEET_MLFLOW_TRACING_SQL_WAREHOUSE_ID`, plus `DATABRICKS_HOST` / `DATABRICKS_TOKEN` via SDK conventions. A preflight check compares the experiment's existing Unity Catalog trace location against the configured values and raises a clear configuration error on mismatch.

Span model, implemented in `src/fleet_rlm/observability/turn_tracing.py`:

- Each live Turn opens one `fleet_turn` root `CHAIN` span with MLflow `session_id` and `user` metadata plus `fleet.run_id` and `fleet.session_id` tags.
- `annotate_trace_io()` sets bounded, redacted request inputs and answer outputs on the root span so MLflow LLM judges (Safety, Completeness, RelevanceToQuery) have root-level I/O, and marks the span ERROR for swallowed Turn failures.
- Nested phase spans open only while the root trace is active; all span text is run through the sanitizer with a 1000-character bound, and provider exceptions are never passed to MLflow because their messages can contain prompts or gateway response bodies.
- `mlflow.dspy.autolog` runs with `log_traces=False` because the DSPy callback records full prompts and provider responses, which is unsuitable for traces.
- When the profile sets `expose_trace_id`, `current_turn_trace_id()` supplies the `traceId` that surfaces as optional `messageMetadata` on SSE `start`/`finish` chunks, in the TUI status line, and in durable assistant UI metadata.

Validate a tracing setup with `uv run python scripts/validate_mlflow_tracing.py`, which emits and checks one GenAI trace under the selected policy.

## Failure diagnostics

`src/fleet_rlm/observability/failure_diagnostics.py` normalizes failures at public transport boundaries without exposing exception text:

- `adapter_parse_error` when the DSPy adapter cannot parse the LM response.
- Daytona provider cause types from `classify_provider_error()`, paired with a status-code category from `provider_status_category()`.
- `unknown` for everything else, reduced to the exception type name.
- `trace_failure_category()` adds `timeout` and `cancelled` categories for internal MLflow metadata.

These categories are what you filter on in logs and SSE error events when triaging Turns.

## Doctor and validation scripts

- `uv run fleet doctor daytona` runs an opt-in disposable probe of the Daytona provider, database, Volume mount, and interpreter; use it before diagnosing a failed Turn.
- `make check-security` runs the same pip-audit plus bandit gate that blocks releases.
- `make daytona-snapshot-check` validates the immutable Snapshot contract on the running setup.
- `scripts/deployment_observability.py` renders the release deployment summary for GitHub Actions and can annotate PostHog when the optional repository variables and secret are configured; without them it is a no-op.
- Live releases and benchmarks require explicit `FLEET_LIVE=1`; see [Features: Live verification](features--live-verification).

## Next steps

- [Deployment](deployment) — release pipeline and snapshot lifecycle
- [Reference: Configuration](reference--configuration) — tracing and logging policy knobs
