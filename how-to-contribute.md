# Contributing overview

Fleet RLM is a backend-first workspace: a FastAPI + SSE Python backend (`src/fleet_rlm/`) plus a
maintained pi-tui terminal client (`tools/fleet-tui/`). There is no web frontend, no `/api/v1`, and
no WebSocket surface; keep changes inside those boundaries. This page covers how work is picked up,
how changes land, and what "done" means. Step-by-step workflow details live in
[Development workflow](how-to-contribute--development-workflow), validation lanes in [Testing](how-to-contribute--testing), and the
style rules in [Coding patterns and conventions](how-to-contribute--patterns-and-conventions).

## Reading path

Read in this order before your first change, from `docs/agent-harness/README.md`:

1. [`AGENTS.md](../../AGENTS.md) — repository agent map, operating model, validation entry points.
2. [`docs/agent-harness/feedback-loop.md`](../../docs/agent-harness/feedback-loop.md) — the local Codex loop.
3. [`docs/agent-harness/architecture-invariants.md`](../../docs/agent-harness/architecture-invariants.md) — backend and generated-file rules.
4. [`docs/reference/codebase-map.md`](../../docs/reference/codebase-map.md) — source layout and ownership map.
5. [`docs/how-to-guides/testing-strategy.md`](../../docs/how-to-guides/testing-strategy.md) — validation lanes by change type.
6. [`src/fleet_rlm/AGENTS.md`](../../src/fleet_rlm/AGENTS.md) for backend work, or
   [`tools/fleet-tui/AGENTS.md`](../../tools/fleet-tui/AGENTS.md) for terminal-client work.

Deeper guides override the root map for their directories; the closest applicable `AGENTS.md` to a
file you edit is the one that governs it.

## Picking up work

Tasks, PRDs, and planning for this repository live as local Markdown under `.scratch/`, which is
gitignored on purpose. The conventions are defined in
[`docs/agents/issue-tracker.md`](../../docs/agents/issue-tracker.md):

- One effort per directory: `.scratch/<effort>/`, with issues at
  `.scratch/<effort>/issues/<NN>-<slug>.md`.
- Claim work by changing `Status: open` to `Status: claimed` before starting; append results under
  `## Answer` and mark `resolved` when finished. At most one Wayfinder ticket per session.
- Archived plans move to `.scratch/archive/<period>/` and are noncanonical; do not link them as
  current specification.

Triage state uses the standard label set from
[`docs/agents/triage-labels.md`](../../docs/agents/triage-labels.md): `needs-triage`, `needs-info`,
`ready-for-agent`, `ready-for-human`, and `wontfix`. `ready-for-agent` means the ticket is fully
specified and safe for an unattended agent; `ready-for-human` means judgment is required.

Glossary and domain language come from [`docs/agents/domain.md`](../../docs/agents/domain.md):
`CONTEXT-MAP.md` is the root index, `CONTEXT.md` covers whole-product concepts, and
`src/fleet_rlm/CONTEXT.md` owns backend terms (Turns, Runs, leases, Skill Cards, Attachment and
Artifact Candidates). Use these names consistently in issues, tests, and review comments.

## Architecture ground rules

The rules in [`CONTRIBUTING.md`](../../CONTRIBUTING.md) that reviewers enforce mechanically:

- Routes stay thin HTTP translators and retrieve runtime modules through
  `src/fleet_rlm/api/dependencies.py`; they never construct stores, engines, LMs, or provider clients.
- Daytona SDK imports stay inside `src/fleet_rlm/daytona/`.
- `RunLifecycle.finish()` owns Artifact publication and Turn Commit; `TurnCoordinator` owns stream
  settlement and cleanup.
- Alembic owns live schema evolution; never add a startup `create_all` path.
- No compatibility aliases, legacy backends, or a graphical frontend contract.
- Never hand-edit `openapi.yaml` or `tools/fleet-tui/src/generated/openapi.ts`; use `make api-sync`.

## Pull requests

`main` is protected and its required status checks reject direct pushes. Base all work on
`origin/main` and land changes through pull requests into `main`. PRs should describe before/after
behavior, list the validation lanes you actually ran, and call out credentialed evidence (live
Daytona lanes, release receipts) that is intentionally outstanding. See
[Development workflow](how-to-contribute--development-workflow) for the commit and PR mechanics.

## Definition of done

A change is done when:

1. `make check` is green (lint, format, typecheck, the non-live test corpus with package coverage,
   `api-check`, `tui-check`, codebase-tree and docs checks).
2. Generated contracts are regenerated, not hand-edited, when HTTP shapes moved (`make api-sync`,
   then verify with `make api-check`).
3. Docs, committed policy, and `.codex/` config move with the implementation; run `make check-docs`
   when any of them changed.
4. Behavior changes are covered by the smallest pytest lane that exercises them, added in the same
   change.
5. No credentials, raw exception text, or provider internals are exposed through API or SSE
   surfaces; public errors stay sanitized.

Report vulnerabilities through the process in `SECURITY.md`, not a public issue.
