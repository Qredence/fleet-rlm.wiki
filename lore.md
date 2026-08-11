# Fleet RLM lore

This is a Git-backed chronology, not a claim that the repository had a single
design from the beginning. Dates are commit dates in the current history.

## 2026-02-06 to 2026-07-12: from package experiment to clean backend

- **2026-02-06** — `a2fc51a4d` introduced the original `rlm-dspy-modal`
  Python package and Typer CLI.
- **2026-02-07** — `c3de2f3a9` recorded the initial `fleet-rlm` content, after
  which the repository accumulated release, documentation, and CI structure.
- **2026-07-12** — `6e5225301` added the clean-backend foundation session
  schema, and `b42a1924c` completed the clean-backend concurrency,
  observability, and promotion gate.
- **2026-07-13** — `754effdb6` replaced the web frontend with a terminal
  client; `e2e11a3c4` aligned tooling with the backend cutover; and
  `24bcc70d4` removed migration-era archives.

## 2026-08-03 to 2026-08-07: native runtime and evidence surfaces

- **2026-08-03** — `04e059132` added the native context capsule and co-located
  execution; `cc1a3168f` projected native RLM deltas through SSE and the TUI.
- **2026-08-04** — `5e5e1df6a` hardened recursive runtime and live
  verification.
- **2026-08-05** — `0aa573419` adopted the native DSPy 3.3.0 contract.
- **2026-08-07** — `835bbfe57` formalized DSPy 3.3.x support,
  `8c4944c38` streamed native Daytona execution, `9c13d455f` projected typed
  Runtime Events over SSE, and `9cd0fc095` rendered native streaming
  scrollback in the TUI. `a163802b2` documented the resulting contracts.

## 2026-08-08 to 2026-08-09: boundaries become vocabulary

- **2026-08-08** — `249c59829` added preparation heartbeats and cancelled-turn
  tombstones. `b5deb7e22` introduced the dedicated bridge service loop and
  lock-free host I/O. `95691f239` completed workspace/project CRUD.
- **2026-08-09** — `0b5f197a5` added the full Workspace Memory lifecycle and
  per-Turn digest injection. A sequence of refactors (`855980ae8` through
  `120919733`) moved execution, claims, lifecycle, and callers to the Run
  vocabulary. `5f135dd6d` defined the canonical durable `AssistantPart`
  vocabulary, while `86ca3f8db` typed Fleet UI transport chunks.

## 2026-08-10 to 2026-08-11: hardening and Phase 8 freeze

- **2026-08-10** — `91117f8d5` added deterministic relevance search and
  `6f455f2c0` injected relevant and recent context. `7ebab700f` and
  `c5442513d` introduced provenance-aware memory records. `5cf2da2a3`
  documented the Phase 8 architecture freeze.
- **2026-08-11** — `c1da5d6fb`, `d33af17e5`, and `5b0c3b175` hardened
  cross-process memory mutation, gated run-scoped candidates, and promoted
  candidates after commit. The latest tests, including `742a21b2e`, certify
  live memory semantics and forbid explore-first detours in the MVP first
  turn.

The current shape therefore reflects several dated cutovers: native DSPy is
the execution contract, Daytona is the sandbox boundary, Runtime Events and
SSE are live evidence contracts, and durable `AssistantPart` values are a
separate replay contract.
