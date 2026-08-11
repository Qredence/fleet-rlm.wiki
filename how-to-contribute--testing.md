# Testing

Choose the narrowest lane that covers the change, then escalate when a
contract moves. The default test lane is credential-isolated.

## Test inventory

| Lane | Repository path or command | Use |
| --- | --- | --- |
| Backend unit | `tests/unit/backend/` | Domain, routes, adapters, configuration, runtime |
| Script unit | `tests/unit/scripts/` | Maintained helper behavior |
| Contracts | `tests/contracts/backend/` | HTTP, persistence, packaging, composition, boundaries |
| End to end | `tests/e2e/` | Local process and request flows |
| TUI | `tools/fleet-tui/src/tests/`, `tools/fleet-tui/src/tui/tests/` | Stream, projection, store, commands, rendering |
| Database | Tests marked `db` | Explicit database behavior |
| Live Daytona | `tests/live/backend/` | Credentialed provider and durability proof |

Focused examples:

```bash
uv run pytest tests/unit/backend/path_to_test.py -q
uv run pytest tests/contracts/backend tests/e2e -q -n 0
pnpm --dir tools/fleet-tui run test
```

## Primary gate

```bash
make check
```

This runs Ruff, `ty`, non-live backend/script/contract/e2e tests, API and
stream contract checks, the TUI checks, codebase-tree checks, and documentation
checks. The Makefile masks local `FLEET_*` provider and database values and uses
at most two xdist workers by default.

Additional gates:

```bash
make test-unit
make test-contract
make test-daytona-cov
make check-security
make check-deps
make check-release
```

`make test-daytona-cov` writes `.scratch/coverage/daytona.xml`; coverage is a
non-live signal, not a replacement for provider-backed tests.

## Explicit lanes

For an explicitly configured empty database:

```bash
uv run alembic upgrade head
uv run alembic check
```

Credentialed Daytona pytest lanes require authorization and `FLEET_LIVE=1`:

```bash
FLEET_LIVE=1 uv run pytest tests/live/backend/test_fleet_rlm_daytona_mvp.py -q -n 0 --timeout=900
FLEET_LIVE=1 uv run pytest tests/live/backend/test_attachment_artifact_durability.py -q -n 0
```

Live verifiers write bounded JSON receipts under `.scratch/`. Receipts are
candidate-specific and must not contain credentials, prompts, generated code,
or provider responses.
