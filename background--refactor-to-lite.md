# Refactor to Lite

Before October 2026 the repository held a larger, multi-package application with a TypeScript
terminal. Fleet RLM Lite replaced it with one Python package. This page records what was removed,
when, and what took its place.

Active contributors: Zachary Bensalem

## What the legacy architecture was

Visible from deleted paths in git history:

- A multi-package Python backend with `src/fleet_rlm/daytona/` (sandbox client, session manager,
  interpreter) and `src/fleet_rlm/rlm/` (events, program, runner) rather than today's `sandbox/` and
  `engine/` layout.
- A TypeScript/Ink terminal application. The current wiki and README explicitly reject claims about
  a Node TUI (`ARCHITECTURE.md` says the runtime "is not the former multi-package backend or
  TypeScript terminal application").
- Evaluation machinery that included acceptance campaigns and a scorer lockfile, plus separate
  `sub_rlm` code paths.
- Documentation under `docs/how-to-guides/` describing the older integration.

The old committed wiki described this world too: `applications/ink-terminal.md`,
`systems/fastapi-web-layer.md`, and a 35-page tree that no longer matches the code.

## When it changed

| Date | Event |
| --- | --- |
| 2026-10-17 | Destructive refactor commits: `refactor(store)!: use the Daytona Volume as the only workspace file store` (956877e7c), `refactor(optimize)!: remove acceptance campaigns and scorer lockfile` (0a118ef19), `refactor: remove unreferenced evaluation, skills and sub_rlm code` (bd4b9d633), `refactor(sandbox): use the Daytona file API where it keeps the symlink checks` (050b09728) |
| 2026-10-19 | PR #623 `feature/fleet-rlm-lite` merges as 23df6de0e: "refactor: replace legacy application with Fleet RLM Lite" |
| 2026-10-19..20 | Post-merge CI and reliability work: CircleCI migration, PyPI release hardening, "fix: make session reads durable and recover lost leases" (HEAD 26e199728) |

Between the last pre-refactor wiki commit (b673587d) and HEAD, the diff is 753 files changed,
31,825 insertions, and 175,967 deletions. Roughly five lines were removed for every line added.

## What replaced it

| Legacy | Current |
| --- | --- |
| `src/fleet_rlm/daytona/*` | `src/fleet_rlm/sandbox/` (manager, interpreter, repl, runtime) |
| `src/fleet_rlm/rlm/*` | `src/fleet_rlm/engine/` (signatures, programs, turn, children) |
| TypeScript/Ink terminal | `src/fleet_rlm/tui/` with Textual and a Rich fallback |
| Multiple packages and services | One package with one `fleet` entry point |
| Acceptance campaigns, scorer lockfile | Native `dspy.GEPA`, candidate manifests, approval identity checks |
| Workspace bytes in Postgres tables | Daytona Volume as the only workspace byte store |
| GitHub Actions quality workflow | CircleCI quality gate and guarded releases |

The one deliberate continuity is naming: persisted tables keep the `fleet_lite_` prefix
(`fleet_lite_sessions`, `fleet_lite_turns`, and so on) in `src/fleet_rlm/store/db.py`, so the new
schema did not rename existing tables.

## Migration consequences

- Documentation was rewritten around current routes and settings; `docs/index.md` states that runtime
  behavior under `src/fleet_rlm/` is the source of truth and that live Daytona behavior is not
  certified by local docs or CI.
- The package version moved through v0.7.x and reached v0.8.0 with the Lite runtime.
- External resources kept their contracts: PostgreSQL, Daytona organization/Volume/snapshot, the
  Databricks Gateway, and MLflow (local or Databricks) are still required for live work.
- Anything written against the legacy API surface, the Node terminal, or removed evaluation commands
  is obsolete. Current routes are listed in [Endpoints](api--endpoints).

## Why the rewrite likely happened

The commit history does not state a single motive. The evidence points to consolidation: replacing a
multi-package backend and a separate TypeScript client with one Python package, one Store, and one
execution boundary removes duplicated runtime ownership and makes the sandbox contract explicit. Treat
this paragraph as inference, not recorded intent.

## Related

- [Lore](lore) — dated narrative of the whole repository
- [Design decisions](background--design-decisions)
- [Architecture](overview--architecture)
