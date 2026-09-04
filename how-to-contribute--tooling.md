# Tooling


The repository uses uv for Python, pnpm for the terminal client, Ruff and ty
for static checks, Make targets for repeatable validation, and CI workflows
for release and live-provider lanes.

## Python toolchain

The backend package is `fleet-rlm` `0.7.6`, supports Python 3.11 through 3.13,
and uses `src/fleet_rlm/` as its package root. Install development tools with
`uv sync --all-extras --dev`. Console entry points are `fleet` and
`fleet-rlm`.

- Ruff runs lint and format checks.
- `uv run ty check src` type-checks application code.
- `make check-deps` runs deptry.
- `make check-security` runs pip-audit and bandit.
- `make precommit-run` runs repository hooks.

## Makefile inventory

The main targets are:

- setup: `install`, `install-dev`, `install-all`;
- development: `dev`, `format`, `format-check`, `lint`, `typecheck`;
- tests: `test`, `test-unit`, `test-contract`, `test-packaging`, `test-db`,
  `test-daytona-cov`;
- live benchmarks: `benchmark-daytona-lifecycle`,
  `benchmark-native-long-context`;
- quality: `check`, `check-release`, `check-docs`, `check-security`,
  `check-deps`, `check-codebase-tree`, `check-dependency-boundaries`,
  `api-check`, `stream-check`, and `tui-check`;
- generation: `api-sync`, `stream-sync`, `profile-matrix`;
- provider/release: `daytona-snapshot-create`, `daytona-snapshot-check`,
  `build`, `build-release`, and `release`.

`make check` is the broad local gate. It runs lint, format, type checks,
non-live coverage, API/TUI checks, dependency-boundary checks, and docs checks.

## Generators

- `scripts/openapi_tools.py` owns `openapi.yaml` and generated TUI HTTP types.
- `scripts/generate_tui_chunk_validation.py` owns generated stream validation.
- `scripts/generate_stream_fixture.py` owns the TUI turn-stream fixture.
- `scripts/generate_profile_matrix.py` derives the policy matrix from
  `config/fleet.toml`.
- `scripts/validate_release.py` checks release hygiene, metadata, and wheel
  contents.

Do not hand-edit generated contracts under
`tools/fleet-tui/src/generated/`; use the root generation targets.

## CI

GitHub Actions contains the manual live benchmark and release workflows.
CircleCI runs the main quality, lint/type, backend test, coverage, compatibility,
TUI, deployment, and rollback configuration. PyPI publishing is opt-in.

## TUI toolchain

`tools/fleet-tui/package.json` requires Node `>=22.19.0` and pins pnpm
`11.15.1`. Runtime packages include `@earendil-works/pi-tui` `0.84.2` and
`highlight.js` `10.7.3`. Development tools include Biome `2.5.8`,
TypeScript `5.9.3`, tsx `4.23.1`, openapi-typescript `7.13.0`, and Vitest
`4.1.10`.

Use `make tui-check` for the complete client lane. It runs API and stream
checks, format/lint/type checks, and the Vitest suite from
`tools/fleet-tui/`.
