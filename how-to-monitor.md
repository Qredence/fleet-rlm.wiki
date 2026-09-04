# Monitoring

Fleet RLM has process logs, optional MLflow traces, policy-controlled PostHog
analytics, benchmark reports, and a disposable Daytona doctor. It does not
ship a Prometheus metrics service, dashboard definitions, or alert thresholds.
Implementation detail is in [Observability](systems--observability).

## Logging

The backend uses Python logging at the level in
`config/fleet.toml` (`INFO` in the committed policy). Logs describe startup,
composition, policy failures, provider lifecycle, tracing setup, and
sanitized failure categories. Model-generated code and raw provider errors are
not copied into host logs.

`fleet cli` writes supervised backend output to timestamped files under
`.fleet_rlm/logs/` and maintains `latest.log`. When the selected policy uses
the local MLflow URI, the supervisor also writes the MLflow process to a
timestamped file and maintains `mlflow-latest.log`. `fleet web` and
`fleet-rlm serve-api` log directly to the terminal.

## Tracing

The current `daytona-recursive` policy enables fail-soft MLflow tracing at
`http://127.0.0.1:5001`. `fleet cli` starts or reuses a version-compatible
local MLflow server. Every live Turn can have preparation and execution
`fleet_turn` spans, nested phase spans, and DSPy autolog spans.

If `mlflow.expose_trace_id` is enabled, copy `traceId` from the `start` or
`finish` SSE metadata and search for it in the configured MLflow UI.
`scripts/validate_mlflow_tracing.py` is the explicit probe for one trace.
Tracing setup, export, and shutdown are fail-soft and never settle a Turn.

## Analytics and execution evidence

PostHog events are enabled by policy but stay inactive when the named
`POSTHOG_PROJECT_TOKEN` value is absent. The client stores one stable
per-installation id under the configured data root. It does not use the local
user id as an analytics identity.

RLM delegation metrics are Run-scoped and content-free. The counters include
role/depth LM calls, latency, token totals, child starts/completions, fallback
calls, and peak child concurrency. They feed traces and benchmark receipts but
are not a public API response.

## Benchmarks

The current Makefile exposes two benchmark entry points:

- `make benchmark-daytona-lifecycle` runs
  `scripts/benchmark_daytona_lifecycle.py` with `FLEET_LIVE=1` and writes a
  local JSON report.
- `make benchmark-native-long-context` runs
  `scripts/benchmarks/run_native_long_context.py` and writes a report under
  `.scratch/benchmark-reports/`.

These are explicit operator actions. The default `make check` lane excludes
live, database, and benchmark markers.

## Diagnostics

`uv run fleet doctor daytona` runs
`run_daytona_doctor()` in `src/fleet_rlm/daytona/diagnostics.py`. It checks
settings, database compatibility, Daytona access, the configured Root RLM,
the expected Volume mount, interpreter behavior, and cleanup. It creates no
Fleet domain rows and reports closed failure categories suitable for sharing
without credentials.

## See also

- [Observability system internals](systems--observability)
- [MLflow tracing](features--mlflow-tracing)
- [Deployment](deployment)
