# Development workflow
Active contributors: Zachary BENSALEM

The branch, code, test, PR, and merge cycle for fleet-rlm, including pre-commit hooks, commit message style, and the no-amend-after-push rule. Start with the setup and run instructions in [Getting started](overview--getting-started) and the quality gate summary in [How to contribute](how-to-contribute).

## Purpose

Define a repeatable change cycle that keeps the codebase green and reviewable: branch off the right base, code against the per-directory conventions, run the right test lane, open a PR with a conventional commit, and merge without rewriting pushed history.

## How it works

For the current Codex Cloud delivery sequence, branch from `dev-0.7`, never from `main` or `master`. The Cloud branch guard in `.codex/cloud-preflight.zsh` refuses to run from `main`/`master` and checks that `HEAD` descends from `origin/dev-0.7`. For ordinary local development the workspace still checks out a branch; the default branch for delivery work is `dev-0.7`.

1. **Branch**: create a topic branch off `dev-0.7`. Prefer small, focused branches that map to one planning note under `.scratch/<feature>/`.
2. **Code**: follow the closest `AGENTS.md`. Use `uv run` for Python commands, not bare `python3`. Reach LLM providers through `dspy.LM`, not direct `litellm`; the `tests/unit/test_litellm_invariant.py` test forbids direct application LiteLLM use. Keep provider enum Literals wire-protocol-named (`openai_responses`, `openai_chat_completion`, `anthropic_messages`).
3. **Test**: run the smallest lane that covers the change, then escalate when contracts move. See [Testing](how-to-contribute--testing) for the matrix.
4. **PR**: push the branch, open a pull request against `dev-0.7`, describe what the branch adds relative to the base, and let CI run the same non-live surface that `make check` enforces locally.
5. **Merge**: land with squash or rebase as the repo prefers, then narrow follow-up commits for any fix discovered after push.

## Commit message style

Commit messages follow Conventional Commits. Common prefixes from the repository history: `fix:`, `feat:`, `docs:`, `chore:`, `test:`, `refactor:`, `ci:`, `build:`, `perf:`, `style:`, plus scoped forms such as `fix(tui):`, `feat(rlm):`, `test(live):`, `refactor(server):`. Keep the subject sentence case and imperative, and scope by subsystem where it helps. Examples:

```text
fix: resolve code-quality scanner findings in rlm and benchmark script
feat(rlm): Add bounded recursive fan-out
test(live): forbid explore-first detours in mvp first turn
chore(deps): bump pypdf in the uv group across 1 directory
```

Two hard rules:

- Never amend commits already pushed to remote. Use a narrow follow-up commit for fixes discovered after push.
- Run `git diff --check` before committing so whitespace errors do not reach the tree.

## Pre-commit

Install the hooks once, then let them run automatically:

```bash
make precommit-install      # installs pre-commit and pre-push hooks
make precommit-run          # runs pre-commit on all files
```

`.pre-commit-config.yaml` wires:

- pre-commit-hooks v6.0.0 (large files, case and merge conflict checks, EOF and trailing whitespace fixers, YAML check)
- ruff-check (with `--fix`) and ruff-format on `pre-commit`
- a local `ty-check` hook running `make typecheck` on `pre-commit`
- a local `backend-fast-tests` hook running `make test-fast` on `pre-push`

The pre-push hook runs the fast backend lane before every push, so pushed branches carry a green fast-lane result.

## Full gate before commits

When the user or phase completion requires it, run the complete validation before committing:

```bash
make check
make check-security
make build-release
make check-release
git diff --check
```

`make check` runs lint, format-check, typecheck, the canonical non-live test lane with Daytona branch coverage, `api-check`, `tui-check`, `check-codebase-tree`, and `check-docs`. Run `make check-docs` again whenever docs, commands, Codex config, generated contracts, or scripts change.

## Entry points for modification

- Commit policy: `.pre-commit-config.yaml`, `Makefile`
- Cloud delivery base and guard: `.codex/cloud-preflight.zsh`, `.codex/workspace-bootstrap.zsh`
- Per-area conventions: root `AGENTS.md`, `src/fleet_rlm/AGENTS.md`, `tools/fleet-tui/AGENTS.md`, `scripts/AGENTS.md`

## Key source files

| File | Role |
| --- | --- |
| `Makefile` | quality, test, release, pre-commit, utility targets |
| `.pre-commit-config.yaml` | pre-commit and pre-push hook definitions |
| `.codex/cloud-preflight.zsh` | Cloud branch guard and preflight checks |
| `.codex/workspace-bootstrap.zsh` | locked-deps bootstrap for Cloud workspaces |
| `.circleci/config.yml` | CI workflow and job definitions |
| `.circleci/test-suites.yml` | smart test-selection suite definitions |
| `docs/how-to-guides/testing-strategy.md` | validation lanes by change type |

See [Patterns and conventions](how-to-contribute--patterns-and-conventions) for commit and validation workflow details, and [Tooling](how-to-contribute--tooling) for the underlying commands.
