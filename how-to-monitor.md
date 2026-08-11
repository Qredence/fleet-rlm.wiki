# Monitoring and diagnostics

Fleet exposes operational evidence through logs, typed Runtime Events, and
optional MLflow traces. Runtime Events flow through the backend SSE projection
and pi-tui; they are the product evidence stream, not a replacement for
sanitized operational logs.

## Logs

The selected TOML policy controls Fleet and DSPy log level. In supervised local
runs, inspect `.fleet_rlm/logs/`.
Useful structured failure fields include normalized cause type and provider
status category. Logs may include exception information for operator
investigation, but never log credentials, tool arguments, prompts, generated
programs, or provider response bodies.

## MLflow tracing

`src/fleet_rlm/observability/mlflow_runtime.py` owns lifespan startup and
shutdown; `tracing.py` owns configuration/sanitization; `turn_tracing.py` owns
per-Turn spans. When enabled, a Turn uses a `fleet_turn` root span and bounded
phase spans. Async export and sampling are policy settings. A failed setup or
flush marks tracing unavailable and continues the application; it does not fail
the Turn.

Trace content is readable but bounded by `mlflow.trace_content_max_chars` and
sanitized at export. Treat local or managed MLflow destinations as sensitive
consumers. `mlflow.expose_trace_id` can add an optional `traceId` to existing
start/finish metadata; it does not create a new Runtime Event kind.

## Failure diagnosis

1. Reproduce with a deterministic unit, contract, or E2E test.
2. Check the selected profile and whether tracing is enabled.
3. Inspect sanitized logs and the SSE/TUI terminal lifecycle.
4. Classify provider failures as auth, quota, network, timeout, provider 5xx,
   request validation, mount mismatch, interpreter, or unknown.
5. Use `uv run fleet doctor daytona` for an explicit disposable provider/mount
   probe, or an authorized live test for real durability evidence.

There are no repository-defined alert thresholds or SLOs in this page. Use
only deployment dashboards and health checks explicitly configured by the
operator; do not infer alerts from log volume.

## Release observability

The release workflow can call
`scripts/deployment_observability.py`
to publish a release summary using configured deployment URLs. This is a
release annotation path, not a runtime health guarantee. Validate the installed
wheel and `/openapi.json` smoke test before treating a release as usable.
