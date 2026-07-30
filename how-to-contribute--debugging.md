# Debugging

Fleet RLM exposes failures through closed, sanitized errors with correlation IDs, optional MLflow trace IDs on the SSE stream, and supervised backend logs on disk. Start from the client-visible error and correlation ID, then consult backend logs, the Daytona doctor probe, or the MLflow trace as needed. Broader tracing background is in [Observability](systems--observability).

## Logs

`fleet cli`, `fleet deno`, and `fleet web` are supervised by `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/supervisor.py`, which writes per-run backend logs as `.fleet_rlm/logs/backend-<timestamp>.log` under the repo root. Supervised local MLflow runs similarly write `mlflow-<timestamp>.log` plus an `mlflow-latest.log` symlink-style convenience path in the same directory. These logs are local-only and untracked.

## Daytona doctor

`uv run fleet doctor daytona` is an opt-in disposable probe for provider, volume, and mount health. `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/diagnostics.py` models the run as `DaytonaDoctorResult` with typed `DaytonaDoctorStep` entries covering database reachability, volume resolution, RLM readiness, sandbox creation, mount verification, execution, and cleanup, each tagged with a `DoctorFailureCategory` when it fails. Read the failing step and category instead of guessing at provider state.

## Tracing and traceId

Databricks MLflow tracing is fail-soft engineering observability controlled by the selected TOML profile; it never changes Turn outcomes. When enabled, live Turns open a `fleet_turn` root span (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/tracing.py` and `observability/turn_tracing.py`)). When policy enables trace exposure, `traceId` appears only as optional `messageMetadata` on existing SSE `start` and `finish` chunks and on the TUI status surface, never as a new RuntimeEvent kind. `scripts/validate_mlflow_tracing.py` validates the tracing plumbing, and `scripts/deployment_observability.py` inspects deployment observability state.

## Error taxonomy and sanitization

Turn-level failure classes live in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/errors.py`: `RLMConfigError` / `RLMModelBundleError` for configuration, and `TurnTerminalError` subclasses `TurnCancelledError`, `TurnTimeoutError`, `TurnNoProgressError`, `TurnIntegrityFailureError`, and `TurnParseExhaustedError` for terminal Turn outcomes. `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_lifecycle.py` assigns these outcomes during settlement. Client-facing messages pass through `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/sanitize.py`, which redacts secret-shaped values (API keys, bearer tokens, passwords, DSNs) so provider failures surface only closed public messages; raw exception text, stack traces, and credentials never reach API clients. `redacted_policy_summary()` in `src/fleet_rlm/config.py` applies the same discipline to configuration reporting.

## Correlation IDs

Every non-2xx API response carries an `x-request-id` header. The TUI client (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/fleet-api-client.ts`) lifts it into `FleetApiError.correlationId`, so a TUI error can be joined against the backend log line with the same request ID.

## Common-error runbook

| Symptom | Likely cause | Where to look / fix |
|---------|--------------|---------------------|
| Startup fails before the runtime starts | `default_profile` in `config/fleet.toml` does not match the command's run environment (for example a Deno profile with `fleet web -e daytona`) | Runtime policy resolution in `src/fleet_rlm/config.py`; README run sections |
| Daytona runs fail on Sandbox creation | Immutable Snapshot missing or stale | `make daytona-snapshot-check` (`scripts/daytona_snapshot.py`) |
| Database errors on boot or Turn commit | Schema not migrated | `uv run python scripts/db_init.py`; Alembic owns live schema |
| Tests unexpectedly skip or fail for missing credentials | Default lanes scrub live env vars via `PYTEST_ISOLATED` | Use `FLEET_LIVE=1` lanes; see [Testing](how-to-contribute--testing) |
| TUI drops or rejects the stream | SSE invariant violation | `tools/fleet-tui/src/fleet-turn-stream.ts` throws on malformed or out-of-order frames; compare against `src/fleet_rlm/api/sse.py` |
| Operator-visible output looks redacted | Sanitizer caught secret-shaped text in a provider failure | `src/fleet_rlm/rlm/sanitize.py`; expected behavior, not a bug |

## Related pages

- [Observability](systems--observability), tracing model and spans
- [Live verification](features--live-verification), credentialed live proof lanes
- [Deployment](deployment), deploy-time diagnostics
