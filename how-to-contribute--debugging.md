# Debugging

Debug from the outside in: reproduce with the smallest deterministic lane,
classify the failure, inspect bounded logs and evidence, then escalate only
when provider or deployment state is required.

## Local runbook

1. Confirm the branch, selected `config/fleet.toml` profile, and clean
   environment boundary. Ambient profile selectors are not authoritative.
2. Start the backend with `uv run fleet web` or
   `uv run fleet-rlm serve-api --port 8000`.
3. For the supervised terminal path use `uv run fleet cli`; logs are under
   `.fleet_rlm/logs/`.
4. Reproduce with a focused unit, contract, or E2E test before using live
   credentials.
5. Run `uv run fleet doctor daytona` only as the explicit disposable provider
   and mount probe.

## Failure classification

Public turn failures are normalized by
`src/fleet_rlm/observability/failure_diagnostics.py`.
Daytona adapter errors are sanitized in
`src/fleet_rlm/daytona/errors.py`.
Use the category and status class in logs; do not expose raw exception text to
clients. Auth, quota, network, timeout, provider 5xx, request validation,
mount mismatch, interpreter, and unknown failures have different remediation
paths.

## Signals to inspect

- HTTP and SSE contract problems: run `make api-check`, then inspect
  `src/fleet_rlm/api/sse.py` and the generated contract only after regeneration.
- Turn ordering, cleanup, or commit problems: inspect
  `src/fleet_rlm/chat/turn_coordinator.py` and
  `src/fleet_rlm/chat/run_lifecycle.py` with their focused tests.
- Workspace/path failures: inspect validation in
  `src/fleet_rlm/files/workspace_validation.py` and the Daytona workspace
  adapters. Paths must remain inside the validated workspace scope.
- MLflow problems: tracing is fail-soft. Inspect the lifecycle state and
  warnings from `src/fleet_rlm/observability/mlflow_runtime.py`; a missing
  trace must not change Turn outcome.

Do not paste `.env`, provider payloads, generated programs, private paths, or
stack traces into issues or receipts. Prefer a test name, sanitized category,
status class, candidate SHA, and bounded timing.
