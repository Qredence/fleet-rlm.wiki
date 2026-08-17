# Pitfalls

The danger zones compiled from the root `AGENTS.md`, `src/fleet_rlm/AGENTS.md`, `src/fleet_rlm/CONTEXT.md`, `docs/reference/codebase-map.md`, and `docs/architecture.md`. Each entry names the trap, what goes wrong if you ignore it, and the guard that enforces the rule. Most guards fail closed.

## Constructing runtime modules in routes

What goes wrong: routes stop being thin HTTP translators, credibility of the lifespan-installed inventory collapses, and tests can no longer swap the whole runtime. Guard: routes retrieve composed modules through the aliases in `src/fleet_rlm/api/dependencies.py`; the architecture-statement docs and tree checks require it (`docs/reference/codebase-map.md` hard boundaries).

## Hand-editing generated artifacts

What goes wrong: `openapi.yaml`, `tools/fleet-tui/src/generated/openapi.ts`, and the TUI chunk validation fixture drift from the FastAPI models, and the next `make api-sync` silently regenerates over your edit. Guard: `make api-check` inside `make check` diffs regenerated output; only `make api-sync` owns those files.

## Ambient environment selectors

What goes wrong: exporting `FLEET_CONFIG_PROFILE` or `FLEET_RUN_ENVIRONMENT` appears to switch profiles but does nothing, so you debug against the wrong runtime. Guard: these selectors are explicitly ignored; only `[config] default_profile` in `config/fleet.toml` (or the loopback settings API) selects a profile, and only env vars named by that policy supply secrets.

## Live credentials in tests

What goes wrong: a local `FLEET_DAYTONA_API_KEY` env leaks into the pytest process and "unit" tests issue real provider calls. Guard: the `PYTEST_ISOLATED` env in the `Makefile` empties live credential variables for default test targets; live runs require explicit `FLEET_LIVE=1` under `tests/live/backend/`.

## The sync interpreter seam

What goes wrong: assuming DSPy's synchronous `CodeInterpreter.execute()` path blocks the host event loop starves heartbeats and claim liveness during long code steps. Guard: `src/fleet_rlm/daytona/dspy_sync_bridge.py` confines the async-to-sync bridge to an allowlisted seam that blocks only the DSPy worker thread; everywhere else stays native async.

## Workspace delete and edit semantics

What goes wrong: expecting recursive deletes, force flags, or symlink traversal deletes the wrong thing or fails mysteriously; expecting a separate host read-then-write of checksum preconditions opens a cross-Sandbox TOCTOU window. Guard: WS-7 semantics are strict (regular files and EMPTY directories only, never recursive, never following symlinks, non-regular nodes fail closed), and `expected_sha256` preconditions compare-and-mutate inside one mounted Workspace agent operation with target locking and inode revalidation (`src/fleet_rlm/daytona/workspace_agent.py`, `src/fleet_rlm/files/workspace_tools.py`).

## Duplicate memory ids

What goes wrong: two persisted memory records with the same id get an arbitrary row silently selected, and `edit_memory`/`forget` address the wrong memory. Guard: `src/fleet_rlm/daytona/workspace_memory.py` fails closed on duplicate persisted ids; listed rows always have one addressable id (fresh v3 id, or v1 id derived from canonical text plus occurrence).

## Reintroducing removed surfaces

What goes wrong: `/api/v1`, WebSocket execution, a dual-serve compatibility path, or a classic renderer reappears alongside the canonical contract and forks every client assumption. Guard: removed in the 2026-07-13 cutover and affirmatively banned in `src/fleet_rlm/AGENTS.md` and `docs/architecture.md`; there is no compatibility runtime to hang them on.

## Benchmark profiles gaining observability

What goes wrong: tracing or analytics overhead pollutes reported latency and benchmark history becomes incomparable across runs. Guard: `[profiles.daytona-bench.mlflow] tracing_enabled = false` and `[profiles.daytona-bench.posthog] enabled = false` (and the `daytona-bench-40` pair) in `config/fleet.toml` override the on-by-default global policy; keep them that way.

## Constructing an RLM with an injected interpreter

What goes wrong: pinning an interpreter into the `dspy.RLM` constructor ties REPL state to the wrong lifetime and fights DSPy's per-call `REPLHistory` ownership, breaking per-Run isolation and release. Guard: `src/fleet_rlm/AGENTS.md` fixes the supported surface as `await rlm.acall(interpreter, **named_inputs)` with caller-owned shutdown; the factory in `src/fleet_rlm/rlm/factory.py` is fail-closed.

## Turn commit failing mid-flight

What goes wrong: assuming the success terminal already sent to the client means history was persisted produces phantom assistant turns and double-execution refunds. Guard: `RunLifecycle.finish()` owns atomic commit and failure settlement in `src/fleet_rlm/chat/run_lifecycle.py`; a failed commit advances no Session history, publishes no Artifact identity, and claim/heartbeat infrastructure gates a success terminal until commit is durable.

## PostHog and MLflow policy gates

What goes wrong: assuming analytics or tracing exist on every profile misleads diagnosis; disabling them in code also breaks the policy model. Guard: both are TOML gated (`[defaults.mlflow]`, `[defaults.posthog]`, per-profile overrides), initialized fail-soft from the FastAPI lifespan, and must never change a Turn outcome; `traceId` may only ride `messageMetadata` on existing SSE chunks, never a new RuntimeEvent kind.

## See also

- [Design decisions](background--design-decisions) for the rationale these guards protect.
- [How to monitor](how-to-monitor) for diagnosing failures with the existing signals.
