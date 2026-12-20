# Logging

Fleet-RLM logs through Python's standard `logging` module, with `_LOG = logging.getLogger(__name__)` in most backend modules. Structured turn and tool evidence goes to a separate activity pipeline rather than to logs. This page describes where logs come from, what levels are used, and how secrets are kept out of them.

## Where logs go

In local development and `fleet-rlm serve`, Uvicorn configures process logging to stdout/stderr. There is no repository-defined file sink, JSON formatter, or log rotation. Planned deployments collect process logs with their own infrastructure.

Uvicorn access logging is filtered at startup: `backend/src/fleet_rlm/api.py` attaches `chatgpt_plan.CallbackLogFilter` to the `uvicorn.access` logger while the app runs (and removes it on shutdown) so OAuth callback query parameters are not logged.

## Levels and conventions

- **WARNING** for handled failures: workspace startup failure (`SandboxStartupError`), Daytona request failure, MLflow delivery/capture failures, sandbox cleanup failures, skipped invalid installed Skills, permissive private file modes during optimization, and failed turns (`Turn %s failed (%s)`).
- **INFO** for lifecycle facts: MLflow tracing ready or sanitized fallback, optimized dataset creation, CLI progress, cost logs, and skipped memory consolidation due to missing submodel or full worker capacity.
- **DEBUG** for non-fatal detail such as failed TypeSafe model metadata lookups in offline calibration.

Messages include error class names or short reasons, not stack traces or credential values. Where exception detail is needed for local diagnosis, `exc_info=True` is used on specific failure paths (for example Daytona cleanup failure after an optimization error in `backend/src/fleet_rlm/optimize/offline.py`).

## Secret redaction

`backend/src/fleet_rlm/config.py` provides the redaction primitives:

- `_SECRET_SCAN_RE` matches provider keys (`sk-`, `dtn_`, `tvly-`, `napi_`, `xai-`, `gsk_`, Google/Azure/GitHub tokens), private key blocks, Postgres URLs, URL credentials, bearer tokens, and common secret query parameters.
- `_LOG_SECRET_RE` extends it for log-style CLI assignments (`api_key=`. `token=`, etc.) found inside dataset text.
- `contains_secret`, `database_url_secrets`, `optimizer_settings_secrets`, and `scrub_secrets` are used by `backend/src/fleet_rlm/activity.py`, `backend/src/fleet_rlm/tracing.py`, optimizer supervisors, and log sanitizers.
- Configured secrets in `Settings` are `SecretStr`, so `repr` and validation errors do not show their values.

When adding log statements, log a type name or outcome instead of raw request bodies, provider responses, prompts, memories, or file contents.

## Optimization logs

Optimization worker subprocesses write into `optimization_jobs.log_tail` (bounded to 32 KiB via `OPT_LOG_MAX_BYTES` in `backend/src/fleet_rlm/opt_runner/supervisor.py`), scrubbed with `scrub_secrets` before storage. The browser reads the tail through job detail and the SSE stream. Full logs are not retained by Fleet; the subprocess environment passthrough is an explicit allowlist (`_SUBPROCESS_ENV_PASSTHROUGH`).

## Related pages

- [How to monitor](how-to-monitor)
- [Tracing](how-to-monitor--tracing)
- [Security](security)
- [Optimization](systems--optimization)
- [Debugging](how-to-contribute--debugging)
