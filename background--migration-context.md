# Migration context

The current backend is a hard-cutover product, not a compatibility layer. The
dates and commit references below identify removed or replaced surfaces; use
the current [architecture](overview--architecture) and [API
pages](api) for supported behavior.

## Recorded cutovers

- **2026-07-12** — `6e5225301` established the clean-backend session schema
  and `b42a1924c` completed its concurrency, observability, and promotion gate.
- **2026-07-13** — `754effdb6` replaced the web frontend with the terminal
  client. `e2e11a3c4` aligned tooling with the backend cutover and
  `24bcc70d4` removed migration-era archives.
- **2026-08-01** — `3e2a6dabb` removed the Deno runtime while preserving the
  recursive RLM.
- **2026-08-05 to 2026-08-07** — `0aa573419` adopted native DSPy 3.3.0;
  `835bbfe57` recorded the 3.3.x contract; `8c4944c38`, `9c13d455f`, and
  `9cd0fc095` moved execution evidence through native Daytona, typed SSE, and
  the TUI.
- **2026-08-09** — Run vocabulary replaced rename scaffolding across chat and
  persistence (`855980ae8` through `120919733`), and typed transport plus
  durable `AssistantPart` contracts were introduced by `86ca3f8db` and
  `5f135dd6d`.

## What is no longer a migration target

The old web frontend, classic renderer, legacy `/api/v1` routes, WebSocket
surface, compatibility runtime, ambient profile aliases, and direct
application imports of Daytona SDK objects are not supported extension points.
The repository contains checks such as
`scripts/check_harness_engineering.py` and `scripts/openapi_tools.py` to stop
removed surfaces from returning.

## Why this matters

New code should deepen the current seams instead of restoring adapters:
`src/fleet_rlm/composition/` is the runtime injection boundary,
`src/fleet_rlm/rlm/` is the native execution boundary,
`src/fleet_rlm/api/` owns HTTP translation, and
`tools/fleet-tui/src/` owns terminal projection. A proposed compatibility
surface needs an explicit product decision, not an assumption that old callers
remain supported.
