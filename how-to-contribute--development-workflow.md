# Development workflow

## Set up

The backend supports Python 3.11–3.13. From
`` run:

```bash
uv sync --all-extras --dev
uv run fleet-rlm --help
```

The maintained terminal client requires Node 22.19+ and pnpm:

```bash
pnpm --dir tools/fleet-tui install --frozen-lockfile
```

Use authorized local `.env` values only. Runtime policy comes from
`config/fleet.toml`; only
variable names declared by the selected profile are read.

## Implement narrowly

Routes in `src/fleet_rlm/api/routes/` translate HTTP and retrieve composed
services through `src/fleet_rlm/api/dependencies.py`. They do not construct
engines, repositories, models, or Daytona clients. Daytona SDK imports stay in
`src/fleet_rlm/daytona/`. Runtime Events remain transport-neutral and
`src/fleet_rlm/api/sse.py` owns their public projection.

For backend changes, start with:

```bash
uv run pytest tests/unit/backend/path_to_test.py -q
uv run ruff check path/to/changed.py
uv run ty check src/fleet_rlm

For terminal changes:

```bash
pnpm --dir tools/fleet-tui run format:check
pnpm --dir tools/fleet-tui run lint
pnpm --dir tools/fleet-tui run typecheck
pnpm --dir tools/fleet-tui run test
```

## Generated contracts and schema

Never hand-edit `openapi.yaml` or
`tools/fleet-tui/src/generated/openapi.ts`. After an HTTP shape change run:

```bash
make api-sync
make api-check
```

Use `make stream-sync` and `make stream-check` for the deterministic TUI stream
fixture. Alembic owns live schema evolution:

```bash
uv run alembic upgrade head
uv run alembic check
```

`create_tables` is restricted to explicit SQLite test/local helpers.

## Review and integration

Before review, run `make check`, `make check-release`, and `git diff --check`
when repository contracts move. Use focused conventional commits (`feat:`,
`fix:`, `test:`, `docs:`, `refactor:`, or `chore:`). Do not deploy, push,
migrate a shared database, or run credentialed tests without explicit
authorization. Record skipped live evidence in the pull request.

## Ownership checkpoints

| Change | Primary owner | Checkpoint |
| --- | --- | --- |
| HTTP route or SSE shape | `src/fleet_rlm/api/` | Keep routes as translators; run `make api-sync` and `make api-check`. |
| Daytona integration | `src/fleet_rlm/daytona/` | Keep SDK imports in `daytona/`; use deterministic tests unless live evidence is authorized. |
| Turn lifecycle | `src/fleet_rlm/chat/` and `sessions/` | Preserve `RunLifecycle.finish()` commit/publication ownership and `TurnCoordinator` settlement/cleanup. |
| Schema | `alembic/` and `migrations/` | Use Alembic; do not add startup `create_all`. |
| Terminal UI | `tools/fleet-tui/` | Run pnpm format, lint, typecheck, and test lanes. |
