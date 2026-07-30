# Patterns and conventions

The conventions below are enforced by lint, tests, or `scripts/check_codebase_tree.py`, not just by review. The canonical rules live in `AGENTS.md` and `src/fleet_rlm/AGENTS.md`.

## Module boundaries

- The Daytona SDK is imported only inside `src/fleet_rlm/daytona/`. Everywhere else talks to Protocols and value types.
- DSPy private-protocol knowledge stays behind `src/fleet_rlm/rlm/dspy_contract.py` (construction/usage) and `src/fleet_rlm/rlm/dspy_interpreter_contract.py` (inject/`FinalOutput`). Routes and chat modules never touch `dspy.RLM` internals.
- Scripts import the installed `fleet_rlm` package; the package never imports scripts.
- `create_app()` in `src/fleet_rlm/app.py` is the only place that wires handlers, routers, the Skill catalog, and lifespan composition.

## LLM access

- Reach LLM providers through `dspy.LM` only; never import `litellm` in application code (`tests/unit/test_litellm_invariant.py` guards this).
- Provider interfaces use wire-protocol Literal unions: `openai_responses`, `openai_chat_completion`, `anthropic_messages` (see `src/fleet_rlm/rlm/lm_factory.py`). Do not add vendor-flavored or `_compatible` enum members.
- LLM profiles stay flat: profile name, provider type, base endpoint, API key env var. No abstraction towers.
- `dspy==3.3.0b1` is pinned exactly; RLM uses `max_iterations` (not `max_iters`). A daily CI job (`.github/workflows/check-dspy-pin.yml`) verifies the pin stays installable.

## Persistence

- Alembic owns the live schema through one canonical baseline in `migrations/versions/`. Runtime startup never calls `create_all` against live PostgreSQL; `create_tables` in `src/fleet_rlm/persistence/database.py` is restricted to explicit SQLite test helpers.
- The in-memory and SQL Turn stores share one pure claim state machine, `transition_claim` in `src/fleet_rlm/chat/turn_claim.py`. Add claim behavior in the pure policy, not per-store.

## Error handling and sanitization

- Client-facing errors are closed, sanitized messages. Never expose `str(exc)`, stack traces, credentials, or Daytona/provider internals through the API; use `src/fleet_rlm/rlm/sanitize.py` helpers.
- Preparation failures before SSE headers are ordinary HTTP errors. Failures after headers produce exactly one sanitized terminal event.

## Day-to-day style

- Everything Python runs through `uv run`; line length 120 under ruff with the families selected in `pyproject.toml`; `ty` is the typechecker.
- Tests use pytest markers (`unit`, `integration`, `contracts`, `db`, `e2e`, `benchmark`, `deno`, `live_llm`, `live_daytona`) with a 30s default timeout; live lanes require explicit `FLEET_LIVE=1`.
- Credentialed scripts load the repo `.env` via `python-dotenv` with `override=False` so process exports win.
- Generated artifacts (`openapi.yaml`, `tools/fleet-tui/src/generated/openapi.ts`) are never hand-edited; regenerate with `make api-sync`.
- The TUI is TypeScript ESM formatted and linted with Biome and tested with Vitest (`make tui-check`).

## Workspace file discipline

The Session Workspace is append/update-only: list, stat, paged read, write-with-overwrite, append. There is deliberately no delete Tool, and overwrite falls back to non-atomic replacement on Volume backends that reject `os.replace` (`src/fleet_rlm/daytona/workspace_fs.py`).

## Related pages

- [Development workflow](how-to-contribute--development-workflow), branch, test, PR cycle
- [Testing](how-to-contribute--testing), lanes and markers
- [Tooling](how-to-contribute--tooling): Make targets, scripts, CI
