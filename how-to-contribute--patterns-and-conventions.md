# Patterns and conventions

The conventions every contribution in this codebase follows. Domain-specific ownership rules live in
the root [`AGENTS.md`](../../AGENTS.md), the backend guide
[`src/fleet_rlm/AGENTS.md`](../../src/fleet_rlm/AGENTS.md), and the deeper tool guides.

## Ownership boundaries

Architecture is organized around explicit ownership. A few rules show up everywhere:

- `create_app()` installs the FastAPI shell, routers, and the static Skill catalog; the lifespan
  installs and disposes the complete runtime inventory. Routes construct nothing.
- `RLMRunner` owns execution; `RunLifecycle.finish()` owns commit and Artifact publication;
  `TurnCoordinator` owns stream settlement and cleanup. No component grabs a neighbor's job.
- In-memory and SQL repositories apply one pure claim policy (`src/fleet_rlm/chat/run_claim.py`)
  inside their own lock/transaction boundaries through a single `transition_claim()` seam.
- The Daytona SDK is imported only inside `src/fleet_rlm/daytona/`; everything else is
  provider-neutral.

The enforced import map is `docs/reference/codebase-map.md` +
[`scripts/check_codebase_tree.py`](../../scripts/check_codebase_tree.py) (`make check-codebase-tree`).

## Fail-closed behavior

Profiles, the interpreter factory, and the Workspace Agent handshake all abort when prerequisites are
missing rather than degrading to weaker behavior. Startup claims eligible nonterminal run rows through
an explicit provider-fence policy; a failed fence restores retryable ownership. When in doubt, add a
failure, not a fallback.

## Bounded budgets

Every unbounded surface gets a cap: a 256 KiB aggregate byte budget for `read_session_history`, a 4 KiB
workspace-memory digest per Turn, 10 MiB upload/artifact/URL caps, bounded deltas for streamed code and
output, and a bounded turn-output budget for `SUBMIT`. Prefer explicit budgets over implicit growth.

## Sanitized public errors

Client-facing surfaces (prepare/startup errors, tool results, tool event views) return closed public
messages. Never expose `str(exc)`, stack traces, provider paths, or credentials through the API or SSE.
Tool events without a declared view expose identity, name, status, and a fixed failure message only.

## Transport-neutral events

Runtime events carry no transport knowledge. `src/fleet_rlm/api/sse.py` alone owns the public AI SDK
UI v1 SSE projection, `src/fleet_rlm/api/ui_stream.py` owns the typed live chunk union, and
`src/fleet_rlm/api/openapi.py` derives the contract from the same models. Product evidence flows
`RuntimeEvents → SSE → TUI`; engineering traces stay in MLflow.

## LLM access

All LLM calls go through `dspy.LM` — never `litellm` directly in application code (the
`[tool.uv].override-dependencies` pin `litellm>=1.87.0` is a security policy mechanism, enforced by
`tests/unit/test_litellm_invariant.py`). Provider enums use wire-protocol spellings
(`openai_responses`, `openai_chat_completion`, `anthropic_messages`), and LLM profiles stay flat
(profile name, provider type, base endpoint, API key).

## Generated contracts

`make api-sync` owns `openapi.yaml`, `tools/fleet-tui/src/generated/openapi.ts`, and
`tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts`. Never hand-edit them; run
`make api-check` after touching the HTTP contract. `make stream-sync` owns the TUI turn-stream fixture.

## Testing conventions

- Lane selection by marker: unit/contracts/e2e run in the default pytest lane (xdist capped at 2
  workers via `PYTEST_XDIST_MAX_WORKERS`); `db`, `live_llm`, `live_daytona` are opt-in.
- Private tests install the credential-free deterministic composition from
  `src/fleet_rlm/composition/testing.py` explicitly; it is not a public runtime profile.
- The default lanes mask local live credentials (`PYTEST_ISOLATED` in the `Makefile`).
- TUI tests use vitest (`cd tools/fleet-tui && pnpm test`).

See [Testing](how-to-contribute--testing) for the full lane map.

## Documentation discipline

Docs, generated contracts, and `.codex/` config move with implementation changes. `make check-docs`
validates docs quality, the profile matrix, and agent-harness freshness. AGENTS.md files describe the
current checkout only and are edited deliberately, not as a side effect.

## Git and PR conventions

`main` is protected; changes land through pull requests against `origin/main`, never direct pushes.
Commit messages follow the scope-based conventional style already in history
(`feat(daytona):`, `fix(rlm):`, `chore(release):`, ...). See [Development workflow](how-to-contribute--development-workflow).
