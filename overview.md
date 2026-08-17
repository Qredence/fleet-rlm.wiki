# Fleet RLM

Fleet RLM is a backend-first workspace for running recursive language models. It runs one fresh DSPy
`dspy.RLM` per turn inside an isolated Daytona sandbox, streams reasoning, code, and output over SSE,
and persists sessions, turns, attachments, artifacts, and workspace memory durably. The maintained
client is the [pi-tui terminal](applications--fleet-tui), which renders the live operator
timeline as it happens.

## What it does

- Executes native [DSPy 3.3.x](https://dspy.ai/) RLMs (`src/fleet_rlm/rlm/`) with a Python REPL
  interpreter per turn, native sub-LM queries, and bounded recursive child RLMs.
- Sandboxes every turn in a [Daytona](https://www.daytona.io/) sandbox with a workspace-scoped volume
  (`src/fleet_rlm/daytona/`), host-mediated tools, and durable workspace memory.
- Streams a typed event vocabulary over SSE (`src/fleet_rlm/api/sse.py`) consumed by the terminal
  client (`tools/fleet-tui/`).
- Persists everything through SQLAlchemy + Alembic (`src/fleet_rlm/persistence/`, `migrations/`).
- Drives runtime behavior from TOML profiles in [`config/fleet.toml`](reference--configuration);
  secrets stay in `FLEET_*` environment variables.

## Quick links

- [Architecture](overview--architecture) — system components and the turn lifecycle
- [Getting started](overview--getting-started) — install, configure, run
- [Glossary](overview--glossary) — project vocabulary
- [Turn pipeline](systems--turn-pipeline) — how a turn is claimed, prepared, executed, and committed
- [RLM runtime](systems--rlm-runtime) — the DSPy contract and interpreter seam
- [Daytona runtime](systems--daytona-runtime) — sandboxes, leases, volumes, and memory
- [HTTP + SSE API](api) — REST endpoints and the live stream
- [Terminal client](applications--fleet-tui) — pi-tui, projection, and commands
- [How to contribute](how-to-contribute) — workflow, testing, debugging, tooling

## Project layout

| Path | Role |
| --- | --- |
| `src/fleet_rlm/` | Canonical Python backend (FastAPI, RLM, Daytona, persistence) |
| `tools/fleet-tui/` | Maintained pi-tui terminal client (TypeScript, Node 22+) |
| `config/fleet.toml` | Runtime policy: profiles, limits, tracing, analytics |
| `migrations/` | Alembic schema migrations |
| `docs/` | Architecture, guides, and reference material |
| `scripts/` | Maintenance, validation, benchmark, and release scripts |
| `openapi.yaml` | Generated OpenAPI contract (owned by `make api-sync`) |

The module-level ownership map lives in
[`docs/reference/codebase-map.md`](../../docs/reference/codebase-map.md) and is mirrored on the
[Systems](systems) pages.
