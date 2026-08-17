# Monitoring

Fleet RLM has no dashboards, SLOs, or alerting beyond CI. What exists is process logging, fail-soft MLflow tracing, policy-gated PostHog analytics, benchmark report scripts, and a disposable diagnostics probe. This page is the operator guide to each of them. For the implementation internals see [Observability](systems--observability) and [MLflow tracing](features--mlflow-tracing).

## Logging

The backend logs to host stdout/stderr using Python's standard `logging` at the level set in `[defaults.logging]` of `config/fleet.toml` (committed default `INFO`). Logged events cover lifecycle edges rather than Turn content: startup and composition outcomes, lifespan install/rollback, profile resolution failures, MLflow tracing setup results (including the "MLflow tracing is unavailable; continuing without traces" warnings), PostHog init, supervisor readiness checks, and sanitized failure classifications from `src/fleet_rlm/observability/failure_diagnostics.py`. Model-generated code and interpreter output are not echoed into host logs; product evidence flows through RuntimeEvents on the SSE stream instead.

When you run `fleet cli`, the supervisor in `src/fleet_rlm/cli/supervisor.py` writes the backend's stdout/stderr to `.fleet_rlm/logs/backend-<timestamp>.log` and points `.fleet_rlm/logs/latest.log` at it (replaced as a symlink each launch). Read `tail -f .fleet_rlm/logs/latest.log` for the current run. When the selected profile uses the local tracking server, the supervisor also launches `mlflow server` against `http://127.0.0.1:5001` and logs it to `.fleet_rlm/logs/mlflow-<timestamp>.log` with an `mlflow-latest.log` symlink. `fleet web` and `fleet-rlm serve-api` are backend-only and log directly to the console.

## Tracing

MLflow tracing is engineering observability only, configured fail-soft by the selected TOML profile in `config/fleet.toml` through `src/fleet_rlm/observability/tracing.py`. `mlflow.tracing_enabled` gates everything; if the tracking backend is unreachable or required settings are missing, the backend logs a warning and continues without traces. Tracing must never change a Turn outcome.

Two destinations exist:

- Interactive profiles (`daytona`, `daytona-recursive`) set `tracking_uri = "http://127.0.0.1:5001"`, the local server the supervisor starts. `configure_tracing` probes HTTP(S) URIs with a 0.5-second socket connect first, so a dead local server never becomes the process-global tracking target.
- The managed profile (`daytona-managed`) uses `tracking_uri = "databricks"` with a Unity Catalog trace location (`trace_catalog`, `trace_schema`, `trace_table_prefix`, plus `tracing_sql_warehouse_id`). Auth stays on `DATABRICKS_HOST` / `DATABRICKS_TOKEN` or databricks-cli, outside Fleet secrets.

The trace sampler is pinned from policy: `configure_tracing` sets `MLFLOW_TRACE_SAMPLING_RATIO` from `mlflow.trace_sampling_ratio` so an ambient environment variable cannot change trace volume. Every exported span passes a sanitizing span processor that redacts credential keys and bounds readable content to `mlflow.trace_content_max_chars`.

Each live Turn opens one `fleet_turn` root span via `src/fleet_rlm/observability/turn_tracing.py`, tagged with `fleet.run_id` and `fleet.session_id`, with nested phase spans and standard DSPy autolog spans underneath. When policy sets `mlflow.expose_trace_id = true`, `src/fleet_rlm/api/sse.py` attaches the trace id as optional `messageMetadata.traceId` on the existing `start` and `finish` SSE chunks, and the TUI shows it in the status line and durable assistant metadata. To investigate a Turn: copy the `traceId` from the SSE chunk or TUI, open the tracking UI (`http://127.0.0.1:5001` locally, or the Databricks experiment for managed), and search that id. `scripts/validate_mlflow_tracing.py` is the standing probe: it emits one GenAI trace under the selected policy and validates an `OK` state, root span, and request/response previews.

## Metrics and analytics

PostHog product analytics live in `src/fleet_rlm/posthog_client.py`, initialized from the FastAPI lifespan and gated by `[posthog]` policy (`enabled`, `project_token_env`, `host`; the committed default targets the EU ingestion endpoint). Routes under `src/fleet_rlm/api/routes/` capture events (for example `turn_created` and `turn_failed` in `src/fleet_rlm/api/routes/turns.py`) through `get_client()` and `get_distinct_id()`. All events share one persistent per-installation identity stored at `<data_root>/analytics-instance-id`; init is idempotent, a no-op when disabled, and exception autocapture is off.

Recursive-delegation counters are separate, Run-scoped, and content-free: `src/fleet_rlm/rlm/delegation_metrics.py` (`DelegationMetrics`) records Root/Sub LM calls by role and depth, token totals, latency, recursive-call and batch counts, depth fallback, child settlement, and peak sibling concurrency. Snapshots feed traces and benchmarks; they never enter the public Turn schema.

## Benchmarks

Two Make targets produce dated JSON reports under `.scratch/benchmark-reports/` (local-only and git-ignored):

- `make benchmark-oolong` runs `scripts/benchmarks/run_prime_oolong.py` against a live backend (`OOLONG_LIMIT ?= 12`, `OOLONG_PROFILE ?= daytona-bench`, output `prime-oolong-<date>.json`).
- `make benchmark-native-long-context` runs `scripts/benchmarks/run_native_long_context.py`, measuring native whole-value URL context at 1/5/10 MiB (output `native-long-context-<date>.json`).

Benchmarks stay traceless and analytics-free: the `daytona-bench` and `daytona-bench-40` profiles in `config/fleet.toml` explicitly set `mlflow.tracing_enabled = false` and `posthog.enabled = false` against the on-by-default global policy, so numbers are not distorted by observability overhead.

## Diagnostics

`fleet doctor daytona` runs the opt-in, disposable probe in `src/fleet_rlm/daytona/diagnostics.py`. It creates one ephemeral, purpose-labelled Sandbox and never touches Fleet domain rows or Sandbox bindings. Seven steps report in order: `settings` (required Daytona settings valid), `database` (connection and Alembic revision compatible), `provider` (Daytona auth and Volume access), `rlm` (configured Root LM satisfies the pinned DSPy RLM action contract), `sandbox` (disposable scoped Volume mount verified), `interpreter` (snapshot diagnostic code runs and prints `fleet-doctor-ok`), and `cleanup` (disposable Sandbox deleted). Each failure maps to a closed category (`auth`, `quota`, `network_timeout`, `provider_5xx`, `mount_mismatch`, `rlm_provider`, `interpreter`, `cleanup`, ...) with a safe user-displayable message, so the doctor never leaks provider internals or credentials while telling you exactly which stage broke.

## See also

- [Observability system internals](systems--observability)
- [MLflow tracing feature](features--mlflow-tracing)
- [Deployment](deployment)
