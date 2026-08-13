# How to contribute
Active contributors: Zachary BENSALEM

Fleet RLM is a backend-first repository with a single source of truth for how to change it: the closest `AGENTS.md`. The root map, `src/fleet_rlm/AGENTS.md`, `tools/fleet-tui/AGENTS.md`, and `scripts/AGENTS.md` each override the parent for their directory. This page summarizes work pickup, the PR process, review expectations, and the definition of done. The concrete cycle lives in [Development workflow](how-to-contribute--development-workflow), test lanes in [Testing](how-to-contribute--testing), failure diagnosis in [Debugging](how-to-contribute--debugging), and the command surface in [Tooling](how-to-contribute--tooling).

## Purpose

Make it predictable to land a change in a codebase that enforces strong separation between the DSPy runtime, the Daytona provider boundary, generated contracts, and a TypeScript client. The operating model is code-first: tests, generated contracts, committed policy, and tracked docs are authoritative, and repo docs stay aligned with implementation changes.

## How it works

Work is picked up from local planning notes under `.scratch/<feature>/` (local-only, git-ignored) and tracked with the issue tracker roles `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. Each change is validated through a lane sized to its blast radius, escalating to the full gate when contracts or generated artifacts move. The full quality gate is `make check`; docs drift and security are separate gates, and release is a distinct, explicitly run sequence.

The current Codex Cloud delivery sequence uses `dev-0.7` as the base branch. The Cloud branch guard in `.codex/cloud-preflight.zsh` refuses to run from `main` or `master` and verifies that `HEAD` is based on `origin/dev-0.7`. Do not use `main` or `master` for that work. Human-gated branches and review follow the repository default `dev-0.7`.

## Commands

| Intent | Command |
| --- | --- |
| Install locked deps | `uv sync --all-extras --dev` |
| Codex Cloud bootstrap | `zsh .codex/workspace-bootstrap.zsh` |
| Primary quality gate | `make check` |
| Docs drift | `make check-docs` |
| Security (pip-audit + bandit) | `make check-security` |
| Release hygiene/metadata | `make check-release` |
| Build + verify distribution | `make build-release` |
| Full release | `make release` |
| Whitespace sanity | `git diff --check` |

## Definition of done

Before committing a change that the user or phase completion requires:

1. Run the full validation gate: `make check`, `make check-security`, `make build-release`, `make check-release`, and `git diff --check`.
2. Keep docs, generated contracts, `.codex/` actions, and committed policy aligned with the implementation. Run `make check-docs` when docs, commands, Codex config, generated contracts, or scripts change.
3. Run `make api-sync` (or at least `make api-check`) when the HTTP contract changes. Never hand-edit `openapi.yaml` or `tools/fleet-tui/src/generated/openapi.ts`.
4. Use narrow follow-up commits for fixes discovered after a push. Never amend commits already pushed to remote.
5. Keep credentials and tokens out of the repository. Never expose provider credentials or raw `str(exc)`, stack traces, or Daytona/provider internals to API clients.
6. For docs-only or workflow-guide changes to the root `AGENTS.md`, treat that as intentional team workflow guidance; continual-learning workspace-fact deltas may stay uncommitted.

## Entry points for modification

- **Runtime**: `src/fleet_rlm/rlm/`, `src/fleet_rlm/chat/` (see `src/fleet_rlm/AGENTS.md`)
- **Provider boundary**: `src/fleet_rlm/daytona/` (exclusive Daytona SDK home)
- **API surface**: `src/fleet_rlm/api/`
- **Client**: `tools/fleet-tui/` (see `tools/fleet-tui/AGENTS.md`)
- **Scripts and release lanes**: `scripts/` (see `scripts/AGENTS.md`)
- **Policy and profiles**: `config/fleet.toml`

## Key source files

| File | Role |
| --- | --- |
| `AGENTS.md` | root operating model and learned preferences |
| `src/fleet_rlm/AGENTS.md` | backend, runtime, API, persistence, Daytona rules |
| `tools/fleet-tui/AGENTS.md` | pi-tui client, SSE projection, state, tests |
| `scripts/AGENTS.md` | maintenance, validation, benchmark, release scripts |
| `docs/agent-harness/README.md` | harness model and reading order |
| `docs/how-to-guides/testing-strategy.md` | test lanes by change type |
| `.codex/cloud-preflight.zsh` | Cloud branch guard and preflight |
| `.codex/workspace-bootstrap.zsh` | locked-deps bootstrap for Cloud workspaces |
| `Makefile` | quality, test, release, and utility targets |

See [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the cross-cutting style rules and [Development workflow](how-to-contribute--development-workflow) for the concrete cycle. For setup and local run details, start at [Getting started](overview--getting-started).
