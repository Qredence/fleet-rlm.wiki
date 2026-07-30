# Development workflow

Local development runs on `uv` for the backend and pnpm for the TUI, with the smallest possible validation lane first and escalation only when contracts move. Generated artifacts and pushed commits are treated as immutable.

## Setup

Ordinary local setup from `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/`:

```bash
uv sync --all-extras --dev
pnpm --dir tools/fleet-tui install --frozen-lockfile
```

Codex Cloud workspaces instead run `zsh .codex/workspace-bootstrap.zsh`, which installs locked dependencies and enforces the Cloud branch guard; do not run it as a generic local setup step. Runtime configuration uses only `FLEET_*` variables and the committed policy in `config/fleet.toml`. Install and run-day-to-day commands are covered in [Getting started](overview--getting-started).

## Branch rule

The base branch for the current Codex Cloud delivery sequence is `dev-0.7`. Never use `main` or `master` as the base, even though `main` remains the remote default.

## Smallest lane, then escalate

Start with the narrowest check that covers the change, per `CONTRIBUTING.md`:

```bash
uv run pytest tests/unit/backend/path_to_test.py -q
uv run ruff check path/to/changed.py
uv run ty check src/fleet_rlm
```

Escalate when behavior or contracts move: `make test-deno` for Deno runtime behavior, `make api-check` whenever HTTP shapes may have changed, `pnpm --dir tools/fleet-tui run test` for terminal changes. Before requesting review, run `make check`, `make check-release`, and `git diff --check`.

## Generated artifacts

Never hand-edit `openapi.yaml` or `tools/fleet-tui/src/generated/openapi.ts`. Regenerate both with `make api-sync` and verify with `make api-check` (see [Tooling](how-to-contribute--tooling)).

## Commit rules

- Focused conventional commits: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`.
- Run `git diff --check` before committing to catch whitespace errors.
- Do not amend commits already pushed to the remote; land fixes as narrow follow-up commits.
- Commit `AGENTS.md` changes only when they are intentional team workflow guidance.
- Do not edit `.plan.md` or attached implementation plans while executing a task.

## Pre-commit

Install the git hooks once (`make precommit-install`, which installs pre-commit and pre-push hooks) and run them over the tree with `make precommit-run`.

## Related pages

- [How to contribute](how-to-contribute), work pickup and definition of done
- [Testing](how-to-contribute--testing), lanes and markers
- [Patterns and conventions](how-to-contribute--patterns-and-conventions), enforced coding rules
