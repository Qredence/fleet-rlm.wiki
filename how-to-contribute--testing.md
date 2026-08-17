# Testing

The validation lane map, from `docs/how-to-guides/testing-strategy.md`, the `Makefile`, and the
pytest and coverage configuration in `pyproject.toml`. For the surrounding workflow, see
[Development workflow](how-to-contribute--development-workflow).

## Suite inventory

| Suite | Path | Purpose |
| --- | --- | --- |
| Backend unit | `tests/unit/backend/` | domain, adapters, configuration, routes, runtime modules |
| Script unit | `tests/unit/scripts/` | supported helper behavior |
| LiteLLM invariant | `tests/unit/test_litellm_invariant.py` | forbids direct application LiteLLM use |
| Backend contracts | `tests/contracts/backend/` | API, persistence, packaging, composition, boundary contracts |
| End to end | `tests/e2e/` | canonical local process and request flows |
| TUI | `tools/fleet-tui/src/tests/`, `tools/fleet-tui/src/tui/tests/` | transport, projection, store, commands, rendering |
| Database | tests marked `db` | explicit configured database behavior |
| Live Daytona | `tests/live/backend/` | credentialed provider proofs (MVP, durability, workspace memory, cancellation, recursion) |

Pytest markers are declared in `[tool.pytest.ini_options]`: `unit`, `integration`, `contracts`,
`db`, `e2e`, `benchmark`, `live_llm`, and `live_daytona`. The global timeout is 30 seconds
(`--timeout=30`, thread method).

## Default fast lane

```bash
make test
```

`make test` runs `tests/unit/backend`, `tests/unit/scripts`, `tests/contracts/backend`,
`tests/unit/test_litellm_invariant.py`, and `tests/e2e` with the marker expression
`not live_llm and not live_daytona and not benchmark and not db`. Two things make this lane safe to
run anywhere:

- `PYTEST_ISOLATED` masks local live credentials by exporting empty `FLEET_DAYTONA_API_KEY`,
  `FLEET_OPENAI_API_KEY`, `FLEET_LLM_BASE_URL`, and `FLEET_DATABASE_URL`, so a local `.env` cannot
  silently select provider composition.
- Parallelism is capped at two xdist workers: `-n auto --maxprocesses=2`, overridable only on a
  runner with verified capacity via `make test PYTEST_XDIST_MAX_WORKERS=<count>`.

Determinism comes from `src/fleet_rlm/composition/testing.py`: private tests install a
credential-free deterministic composition explicitly. It is a test seam, not a public runtime
profile; the only public Run Environment is `daytona`.

## Coverage gate

```bash
make test-daytona-cov
```

This runs the same canonical non-live corpus with branch coverage over all of `src/fleet_rlm`
(`[tool.coverage.run]` sets `branch = true` and `source = ["src/fleet_rlm"]`), fails below 75%
(`fail_under = 75` in `[tool.coverage.report]`, with missing lines printed), and writes
`.scratch/coverage/daytona.xml`. CircleCI runs it as one aggregate job because unit and E2E shards
cannot enforce a package-wide threshold individually.

## Full gate

```bash
make check
```

`make check` chains lint, format-check, typecheck, `test-daytona-cov`, `api-check`, `tui-check`,
`check-codebase-tree`, and `check-docs`. Run it before requesting review.

## TUI lane

```bash
make tui-check
```

This runs `api-check` and `stream-check`, then pnpm `format:check`, `lint`, `typecheck`, and `test`
inside `tools/fleet-tui/` (vitest 4.1.10, biome 2.5.8, TypeScript 5.9.3; Node 22.19+ and pnpm
required). Tests observe the application through an injected deterministic terminal and cover strict
stream state, live/durable ordering, atomic hydration, commands, cancellation, alternate-screen
scroll, and large-history render cost. Individual lanes:

```bash
pnpm --dir tools/fleet-tui run test
pnpm --dir tools/fleet-tui run typecheck
```

## Stream fixture

`make stream-check` verifies the TUI turn-stream fixture against current code through
`scripts/generate_stream_fixture.py`; regenerate it with `make stream-sync` when the stream
projection changes.

## Database lane

Tests marked `db` run only against an explicitly configured database. Alembic owns live schema;
against an empty database use `uv run alembic upgrade head` and `uv run alembic check` for drift.
`create_tables` is restricted to explicit SQLite test/offline helpers.

## Live lanes

Credentialed proofs are opt-in with `FLEET_LIVE=1` and canonical `FLEET_*` configuration. They load
the repo `.env` via python-dotenv with `override=False`, so existing process exports win:

```bash
FLEET_LIVE=1 uv run pytest tests/live/backend/test_fleet_rlm_daytona_mvp.py -q -n 0 --timeout=900
FLEET_LIVE=1 uv run pytest tests/live/backend/test_attachment_artifact_durability.py -q -n 0
uv run python scripts/live_daytona_verify.py \
  --output .scratch/release-ready-mvp/assets/daytona-mvp-proof.json
```

The release-oriented verifier `scripts/live_daytona_verify.py` records a passing receipt at the
exact candidate SHA, verifies provider cleanup and secret isolation, and must be paired with
same-SHA CI, local release, and human attestations before promotion. Select the intended profile
through `[config] default_profile` first (shipped default is `daytona-recursive`); see
`docs/reference/profile-matrix.md` for required provider values. Historical receipts do not prove a
later tip. A live lifecycle benchmark via `make benchmark-oolong` or
`scripts/benchmark_daytona_lifecycle.py` selects per-Turn lifecycle only when create-through-first-
execution p95 is at or below ten seconds across twenty measured sandboxes with full cleanup.
