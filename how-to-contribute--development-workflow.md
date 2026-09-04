# Development workflow

The branch-to-merge cycle for backend (`src/fleet_rlm/`) and terminal-client (`tools/fleet-tui/`)
changes. For what to work on, see [Contributing overview](how-to-contribute); for the lane map, see
[Testing](how-to-contribute--testing).

## Setup

Ordinary local development uses uv:

```bash
uv sync --all-extras --dev
uv run fleet-rlm --help
```

Codex Cloud workspaces instead run `zsh .codex/workspace-bootstrap.zsh`, which installs locked
dependencies and enforces the Cloud branch guard. Do not run that bootstrap as generic local setup;
it is scoped to Cloud environments per `CONTRIBUTING.md`.

Terminal-client work additionally needs Node 22.19+ and pnpm:

```bash
pnpm --dir tools/fleet-tui install --frozen-lockfile
```

Credentials live in a local `.env` or an authorized secret manager. Runtime configuration uses only
`FLEET_*` variables referenced by the selected TOML profile in `config/fleet.toml`; never commit
credentials.

## Branch and commit

`main` is protected and rejects direct pushes (required status checks enforce this). Cut a branch
from `origin/main` for every change and open a pull request into `main`. Never push to `main` or
`master` directly.

Commit messages follow the scoped conventional style already in history, for example
`feat(daytona): install versioned Workspace Agent with fail-closed handshake (P22) (#461)` and
`chore(architecture): integrate and freeze ownership architecture (P25) (#464)`. Common types are
`feat`, `fix`, `refactor`, `test`, `docs`, and `chore`; the scope names the owning area
(`daytona`, `rlm`, `chat`, `events`, `persistence`, `release`, ...). Do not amend commits already
pushed to a shared remote; use narrow follow-up commits instead.

## Iterate

Start with the smallest relevant lane, from `CONTRIBUTING.md`:

```bash
uv run pytest tests/unit/backend/test_config.py -q
uv run ruff check src/fleet_rlm/chat/turn_runtime.py
uv run ty check src
```

For terminal-client changes:

```bash
pnpm --dir tools/fleet-tui run format:check
pnpm --dir tools/fleet-tui run lint
pnpm --dir tools/fleet-tui run typecheck
pnpm --dir tools/fleet-tui run test
```

Keep separation-of-concerns changes close to their production seam: composition inventory tests in
`tests/unit/backend/test_live_composition.py`, Turn execution tests in
`tests/unit/backend/chat/test_turn_runtime.py`, broker source tests in
`tests/unit/backend/daytona/test_broker.py`.

## Pre-review gate

Before requesting review, from `CONTRIBUTING.md`:

```bash
make check
make check-release
git diff --check
```

`make check` is the primary repository gate: ruff lint and format checks, `ty` typecheck, the
non-live pytest corpus with package-wide coverage, `make api-check`, the pi-tui lane, codebase-tree
enforcement, and docs checks. Run `make api-check` whenever HTTP shapes may have moved.

## Generated-artifact discipline

Three artifacts are generated and must never be hand-edited:

- `openapi.yaml` and `tools/fleet-tui/src/generated/openapi.ts`, owned together by `make api-sync`
  (both run through `scripts/openapi_tools.py` plus
  `scripts/generate_tui_chunk_validation.py`). After any HTTP contract change, run `make api-sync`
  and commit the regenerated files.
- `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts`, also owned by `make api-sync`.
- The TUI turn-stream fixture, owned by `make stream-sync`; `make stream-check` verifies it is
  current.

## Documentation obligations

Docs, generated contracts, and `.codex/` config move with implementation changes:

- `docs/index.md` is the documentation reachability root; new current pages must be linked there.
- `ARCHITECTURE.md` and `docs/reference/source-layout.md` describe current ownership; update
  them when ownership moves.
- `scripts/README.md` inventories supported helper scripts; new scripts must be registered.
- Run `make check-docs` when docs, commands, Codex config, or generated contracts change.
- Completed plans go to Git history or the ignored `.scratch/archive/`, never into the tracked docs
  tree.

## Merging

Merge through the pull request once required checks pass. A PR should state before/after behavior,
list the validation lanes that ran, and call out credentialed evidence intentionally deferred (live
Daytona lanes need explicit `FLEET_LIVE=1`; see [Testing](how-to-contribute--testing)).
