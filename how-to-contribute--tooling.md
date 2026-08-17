# Tooling

Build and development tooling: package management, linters, code generators, check scripts, and CI. Usage details for the test lanes are in [Testing](how-to-contribute--testing) and the branch/PR mechanics in
[Development workflow](how-to-contribute--development-workflow).

## Python toolchain

The backend is a uv-managed workspace, package `fleet-rlm` 0.7.1, Python 3.11–3.13, with
`src/fleet_rlm/` as the sole package root (`pyproject.toml`). Dev tooling comes from
`uv sync --all-extras --dev`. Console entry points are `fleet` and `fleet-rlm`
(`fleet_rlm.cli.main`).

- **Ruff** (lint + format, `uv run ruff check`): line length 120, target `py311`. Selected rule
  families: `F` (pyflakes), `E`/`W` (pycodestyle), `I` (isort, `fleet_rlm` first-party with
  `dspy`/`daytona` as known third-party), `N` (pep8-naming), `B` (bugbear), `UP` (pyupgrade),
  `A` (builtins), `Q` (quotes, double), `T20` (print; allowed in `scripts/**` and bundled Skill
  scripts), `ARG`, `RUF`, `SIM`, `LOG`. pydocstyle (`D`) is configured with the Google convention
  but deliberately not selected.
- **ty** (`uv run ty check src`): typechecks `src` only; `tests/` and `scripts/` are excluded, as
  is `src/fleet_rlm/daytona/workspace_agent_runtime.py`, which is remote-loaded source rather than
  host-styled code.
- **pre-commit**: `make precommit-install` installs pre-commit and pre-push hooks;
  `make precommit-run` runs against all files.
- **deptry** (`make check-deps`) and **pip-audit + bandit** (`make check-security`) cover
  dependency and security hygiene.

## Makefile inventory

The `Makefile` groups targets under `make help`:

- Setup: `install`, `install-dev`, `install-all` (uv sync variants).
- Development: `dev` (`fleet web`), `format`, `format-check`, `lint`, `typecheck`.
- Testing: `test`, `test-unit`, `test-contract`, `test-daytona-cov`, `test-db`,
  `benchmark-oolong`, `benchmark-native-long-context`.
- Quality: `check`, `check-release`, `check-docs`, `check-security`, `check-deps`,
  `check-codebase-tree`, `api-check`, `api-sync`, `stream-check`, `stream-sync`, `tui-check`.
- Build and release: `build`, `build-release`, `release`.
- Cloud: `cloud-preflight` (verifies the FastAPI entrypoint boots).
- Utility: `daytona-snapshot-create`, `daytona-snapshot-check`, `profile-matrix`, `clean`,
  `precommit-install`, `precommit-run`, `cli`.

## Generators in scripts/

All generators are invoked through Make; `scripts/README.md` inventories them.

- `scripts/openapi_tools.py` (`generate` / `check`): produces `openapi.yaml` and the TUI HTTP types
  `tools/fleet-tui/src/generated/openapi.ts`; `make api-sync` regenerates, `make api-check` verifies.
- `scripts/generate_tui_chunk_validation.py`: produces
  `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts`, also under `make api-sync`.
- `scripts/generate_stream_fixture.py`: owns the TUI turn-stream fixture
  (`make stream-sync` / `make stream-check`).
- `scripts/generate_profile_matrix.py` (`generate` / `check`): derives
  `docs/reference/profile-matrix.md` from the TOML profiles; `make profile-matrix` regenerates and
  `make check-docs` verifies drift.
- Benchmarks and live proofs: `scripts/benchmarks/run_prime_oolong.py`,
  `scripts/benchmark_daytona_lifecycle.py`, `scripts/live_daytona_verify.py`, plus the live phase
  verifiers and `scripts/daytona_snapshot.py` for the immutable Snapshot contract.

## Check scripts

Enforcement scripts under `scripts/`, wired into `make check`:

- `scripts/check_codebase_tree.py` (`make check-codebase-tree`): enforces the import boundaries
  declared in `docs/reference/codebase-map.md`.
- `scripts/check_docs_quality.py` and `scripts/check_harness_engineering.py`
  (`make check-docs`): documentation quality and agent-harness engineering invariants.
- `scripts/check_agents_md_freshness.py` (`make check-release`): AGENTS.md files stay fresh and
  describe the current checkout.
- `scripts/validate_release.py` (`hygiene`, `metadata`, `wheel` subcommands): release metadata and
  wheel-content validation behind `make check-release` and `make build-release`.

## CI

Two systems share enforcement:

- **GitHub Actions** (`.github/workflows/`): `check-dspy-pin.yml` (daily cron plus PR guard
  verifying the locked `dspy` version is still installable from PyPI), `live-benchmark.yml`
  (manual live backend tests with `FLEET_LIVE=1` and secret-provided credentials),
  `release.yml` (PyPI release with version preflight and trusted publishing).
- **CircleCI** (`.circleci/`): `config.yml` plus `deploy.yml`, `rollback.yml`, `test-suites.yml`.
  The `ci` workflow runs `quality` (release, docs, security, dependency, `api-check`, and
  `stream-check` on a Node-bearing image), `lint-typecheck`, `test-unit`, `test-e2e`,
  `daytona-coverage`, lightweight Python 3.11/3.12 compatibility jobs, and the `tui` job. Opt-in
  PyPI deploy uses Smart Deployments with rollback support.

## TUI toolchain

`tools/fleet-tui/package.json` pins pnpm 10.33.2 as package manager and requires Node 22.19+.
Scripts: `pnpm test` (vitest 4.1.10), `pnpm typecheck` (`tsc --noEmit`, TypeScript 5.9.3),
`pnpm lint` and `pnpm format:check` (biome 2.5.8), `pnpm start` (tsx launcher), and
`pnpm bench:tui` (`src/tui/transcript.bench.ts`) for large-transcript render cost. Generated client
types come from openapi-typescript 7.13.0 via `scripts/openapi_tools.py`, never by hand.
