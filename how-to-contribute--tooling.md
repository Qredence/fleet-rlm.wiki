# Tooling and generated artifacts

Run repository commands from
`` with `uv run`; scripts are
trusted-host maintenance tools and should not be invoked with bare Python.

## Common commands

| Command | Purpose |
| --- | --- |
| `make format` / `make format-check` | Write or verify Ruff formatting |
| `make lint` | Ruff checks |
| `make typecheck` | `ty` checks `src/fleet_rlm` |
| `make api-sync` / `make api-check` | Generate or verify OpenAPI and TUI HTTP types |
| `make stream-sync` / `make stream-check` | Generate or verify the TUI stream fixture |
| `make check-codebase-tree` | Enforce import and route boundaries |
| `make check-docs` | Validate docs and harness contracts |
| `make check-security` | Run pip-audit and Bandit |
| `make build-release` | Build and validate distributions |

Maintained helpers are catalogued in
`scripts/README.md`. Important
boundaries include: `openapi_tools.py` for `openapi.yaml`,
`generate_tui_chunk_validation.py` for TUI chunk tables,
`generate_stream_fixture.py` for stream fixtures,
`generate_profile_matrix.py` for the TOML-derived profile matrix, and
`validate_release.py` for package metadata and wheel contents.

## Generated-file rule

The source of truth for public HTTP contracts is the backend implementation and
OpenAPI generator. Never hand-edit
`openapi.yaml` or
`tools/fleet-tui/src/generated/openapi.ts`.
Run `make api-sync`, inspect the diff, and finish with `make api-check`.
Likewise, use `make profile-matrix` rather than editing the generated profile
matrix. Keep generated changes in the same review as the source change.

## Cleanup and receipts

`make clean` removes local caches and build outputs. Keep benchmark, coverage,
and live receipts in ignored `.scratch/` paths. Never use cleanup commands on
unknown paths or remove another contributor's work.
