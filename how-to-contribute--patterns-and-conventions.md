# Patterns and conventions

Fleet's boundaries are part of the implementation contract. New code should
fit the ownership map in `docs/reference/codebase-map.md` and the narrower
guides in `src/fleet_rlm/AGENTS.md` and `tools/fleet-tui/AGENTS.md`.

## Backend ownership

| Concern | Owner | Do not move it into |
| --- | --- | --- |
| FastAPI app shell and lifespan | `src/fleet_rlm/app.py` | route modules |
| Runtime module lookup | `src/fleet_rlm/api/dependencies.py` | route constructors |
| HTTP translation | `src/fleet_rlm/api/routes/` | domain services |
| Runtime Event projection | `src/fleet_rlm/api/sse.py` | RLM or TUI code |
| UI chunk models/OpenAPI shapes | `src/fleet_rlm/api/ui_stream.py` | hand-written client types |
| Turn orchestration and cleanup | `src/fleet_rlm/chat/turn_coordinator.py` | lifecycle commit code |
| Artifact publication and Turn Commit | `src/fleet_rlm/chat/run_lifecycle.py` | coordinator or route |
| Native RLM execution | `src/fleet_rlm/rlm/runner.py` | API or persistence |
| Daytona SDK access | `src/fleet_rlm/daytona/` | any other package |
| Live database schema | `migrations/` | startup `create_all` |
| Generated HTTP contracts | `make api-sync` | manual edits |

Routes should validate or translate HTTP input, then retrieve composed services
through dependency aliases. They should not construct a database engine,
provider client, model, repository, or Daytona object.

## Runtime and durable contracts

Keep `src/fleet_rlm/rlm/events.py` transport-neutral. Public SSE details belong
in `src/fleet_rlm/api/sse.py`, and durable assistant content belongs in
`src/fleet_rlm/sessions/assistant_parts.py` and
`src/fleet_rlm/sessions/committed_turn.py`. Do not make the storage schema a
copy of a live wire frame.

`RunLifecycle.finish()` is the only owner of successful Artifact promotion and
atomic Turn Commit. `TurnCoordinator` owns stream settlement, terminal ordering,
heartbeats, and cleanup. A failed commit must not publish a Turn or Artifact
identity. Cancellation uses a bounded durable tombstone rather than pretending
that no attempt happened.

The native DSPy contract is isolated in
`src/fleet_rlm/rlm/dspy_contract.py` and
`src/fleet_rlm/rlm/dspy_interpreter_contract.py`. Fleet invokes
`await rlm.acall(interpreter, **named_inputs)` with the caller-owned interpreter
positionally, creates a fresh native RLM per Turn, and owns shutdown for the
interpreter. Do not add direct `litellm` calls to application code.

## Configuration and secrets

`config/fleet.toml` is the policy source. `[config] default_profile` selects
one profile. Only environment variable names explicitly referenced by that
profile may supply credentials or endpoints. Ambient selector variables and
unreferenced `FLEET_*` values are ignored.

Never expose raw provider exceptions, credentials, provider URLs, Sandbox
paths, or stack traces through API responses. Use the bounded public error
categories in `src/fleet_rlm/api/errors.py` and
`src/fleet_rlm/observability/failure_diagnostics.py`.

MLflow is engineering observability, not the product evidence transport. Its
sanitizer in `src/fleet_rlm/observability/tracing.py` must preserve the
credential and private-path boundary. Trace export failures are fail-soft and
must not change a Turn outcome.

## File safety

Workspace and Project paths go through the validators in
`src/fleet_rlm/files/paths.py`, `src/fleet_rlm/files/safety.py`, and
`src/fleet_rlm/files/workspace_validation.py`. Operations are bounded by
configured byte limits, do not follow symlinks, and use SHA-256 preconditions
when the caller supplies them. Delete removes only a regular file or an empty
directory. Edit requires one unique match.

Daytona Volume writes must keep compare-and-mutate operations inside the
mounted agent boundary when provider behavior can create a TOCTOU window.
Workspace Memory mutations use the sidecar lock and publication fallbacks in
`src/fleet_rlm/daytona/workspace_memory.py`; preserve the old bytes if a
fallback publication fails.

## Tests and generated files

Put focused Python tests beside their owning domain under `tests/unit/backend/`;
stable HTTP and import rules belong under `tests/contracts/backend/`; client
behavior belongs under `tools/fleet-tui/src/tests/` or
`tools/fleet-tui/src/tui/tests/`. Mark database, live, benchmark, and
credentialed tests explicitly.

Use `make api-sync` to regenerate `openapi.yaml`,
`tools/fleet-tui/src/generated/openapi.ts`, and generated chunk-validation
tables. Use `make stream-sync` for the TUI stream fixture. Do not hand-edit
generated outputs.

## Naming and style

Use the repository's domain names consistently: Session, Turn, Run, Sandbox,
Workspace, Artifact, Attachment, Skill, Runtime Event, and Interpreter Lease.
Avoid using “request” for a durable Turn or “Workspace” for a Sandbox checkout.
Python follows Ruff's configured rules and a 120-character line limit. TypeScript
state changes go through `store.dispatch` and a pure reducer; do not mutate TUI
state directly.

For the wider workflow, see [development workflow](how-to-contribute--development-workflow),
[testing](how-to-contribute--testing), and [the codebase map](reference--data-models).
