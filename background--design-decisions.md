# Design decisions

The durable architecture choices behind Fleet RLM, with the reasoning recorded in `docs/architecture.md`, `docs/reference/codebase-map.md`, the root `AGENTS.md`, and `src/fleet_rlm/AGENTS.md` / `src/fleet_rlm/CONTEXT.md`. These are the decisions a contributor should preserve unless the project deliberately changes them again. For danger zones, see [Pitfalls](background--pitfalls).

## DSPy-only LLM access

Application code never imports `litellm` or constructs provider clients directly; every LM call goes through `dspy.LM`, with model roles and defaults resolved from the selected TOML profile in `config/fleet.toml`. Why: under pinned DSPy 3.3.x, every `dspy.LM` must resolve a provider anyway, and routing all access through one library keeps the Root/Sub/Routing roles, retry behavior, and `mlflow.dspy.autolog` tracing uniform. Bare compatible-base IDs are normalized through `normalize_model_id` rather than ad-hoc string handling. `scripts/check_codebase_tree.py` and lint policy keep `litellm` out of application code.

## Wire-protocol provider unions and flat LLM profiles

Provider types are Literal unions named after transport protocols (`openai_responses`, `openai_chat_completion`, `anthropic_messages`), not vendor-flavored names, and LLM profiles stay flat: profile name, provider type, base endpoint, API key reference. Why: provider-gate-style abstractions carried vendor assumptions that outlived the SDKs; a wire-protocol name says exactly which request format leaves the host, and flat profiles keep the TOML policy readable and fail-closed when a referenced `*_env` variable is missing.

## Transport-neutral RuntimeEvents with one SSE projection site

Run progress is recorded as transport-neutral RuntimeEvents, closed into the canonical 20-kind vocabulary of `src/fleet_rlm/events/canonical.py` (P24). Only `src/fleet_rlm/api/sse.py` projects the public AI SDK UI v1 stream; OpenAPI derives from the same chunk models in `src/fleet_rlm/api/ui_stream.py`, and generated TUI types mirror it. Why: the project already paid for the opposite design (WebSocket-specific contracts in the 0.4.x era), and dual transport projections drift. One projection site means casing/wrapper compatibility lives in adapters only, and the TUI needs exactly one source-agnostic reducer (`tools/fleet-tui/src/tui/turn-reducer.ts`).

## Caller-owned interpreter with a fail-closed factory

Each Turn gets one fresh native `dspy.RLM` built in `src/fleet_rlm/rlm/dspy_contract.py`, and the interpreter is passed at the call boundary: `await rlm.acall(interpreter, **named_inputs)`. The factory is fail-closed, Fleet or the child lease owns shutdown, and only DSPy's synchronous `CodeInterpreter.execute()` seam receives an allowlisted async-to-sync view. Why: `dspy.RLM` owns an immutable `REPLHistory` per call, so execution state and history belong to separate owners. Injecting an interpreter at construction couples the Run's Python state to the wrong lifetime; passing it at `acall` keeps REPL state per-Run and lets the lease boundary match release and cleanup.

## Ownership split across RLMRunner, RunLifecycle, and TurnCoordinator

`src/fleet_rlm/rlm/runner.py` executes one fresh RLM and emits no terminal event. `RunLifecycle.finish()` (`src/fleet_rlm/chat/run_lifecycle.py`) owns the typed-result snapshot, Artifact promotion, and the atomic Turn Commit or failure settlement. `src/fleet_rlm/chat/turn_coordinator.py` owns stream orchestration, heartbeat, terminal ordering, and cleanup. Why: these three lifetimes have different failure envelopes. Mixing them produced success terminals for uncommitted Turns and leaked interpreter resources; splitting them makes "a successful terminal is only valid after Turn Commit" enforceable in one place, frozen as P25 in `docs/architecture.md`.

## Exclusive Daytona SDK boundary

Daytona SDK imports are confined to `src/fleet_rlm/daytona/`; routes and RLM code speak Fleet-facing adapters (`platform.py`, `session_manager.py`, `sandbox_lease.py`) and provider-neutral binding records from `src/fleet_rlm/runtime/bindings.py`. Why: provider SDK types leaking into routes or events made the backend untestable without credentials and fused the persistence and public contract layers to one provider's vocabulary. The boundary is what lets the private deterministic testing composition swap the whole inventory.

## Testing composition stays out of the runtime

`src/fleet_rlm/composition/testing.py` provides a credential-free deterministic inventory for private tests, imported directly by tests, never re-exported from `composition` and never installed by lifespan. Why: a "deterministic mode" reachable through the public profile path silently changes product behavior under misconfiguration; keeping the test inventory installed only by explicit test code makes every production boot fail closed on missing prerequisites.

## Bounded budgets everywhere

Limits are fixed and checked at boundaries: the 256 KiB aggregate byte budget on `read_session_history` message bodies, the 4 KiB `workspace_memory tail` digest per Turn, 10 MiB upload/artifact/URL caps, bounded output deltas and memory read (256 KiB) and memory record (4 KiB) limits, and DSPy's `max_iters` end-to-end. Why: unbounded inputs degrade into provider-cost blowups and OOMs on a shared Volume; an explicit budget fails closed or truncates with continuation metadata (`truncated`, `bytes_returned`, `skipped_ordinal`) instead of degrading silently.

## Canonical events adaptation rule

Since P24, every new progress surface adapts INTO `src/fleet_rlm/events/canonical.py`; it must not add RuntimeEvent kinds for one consumer (MLflow `traceId`, for example, rides `messageMetadata` on existing chunks) and compatibility shims live only in adapters. Why: open vocabularies multiplied near-duplicate kinds across SSE and durable reload, which is why the TUI used to carry per-source reducers; the closed vocabulary plus one reducer `tui/turn-reducer.ts` ended that.

## At most one tool-provided Signature

Skill resolution admits up to four exact pinned selections, but at most one selected Skill may supply a validated DSPy Signature; `data-analysis` is the only bundled one. Why: multiple custom Signatures would face an ambiguous conversion contract at `rlm.acall` time with no principled tiebreak; one Signature per Turn keeps `src/fleet_rlm/rlm/inputs.py`'s validate-and-serialize step single-sourced.

## Alembic canonical baseline

Alembic owns the live schema through one fresh canonical baseline, and `create_tables` is restricted to explicit SQLite test or offline helpers. `alembic check` against an upgraded empty database gates drift. Why: allowing code to bootstrap tables produced schema drift between installs that shared a database but not a migration version; one migration lineage keeps every dialect on the same typed surface.

## Related pages

- [Pitfalls](background--pitfalls) for what breaks when these are ignored.
- [Migration context](background--migration-context) for why some of these replaced older shapes.
- [Architecture overview](overview--architecture) for the runtime flow itself.
