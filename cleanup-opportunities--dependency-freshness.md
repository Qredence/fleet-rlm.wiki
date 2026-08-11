# Dependency freshness

The dependency policy is intentionally conservative and should be reviewed
against the lock and tests rather than updated mechanically.

## Current review points

- `dspy>=3.3.0,<3.4` is a protocol constraint. `src/fleet_rlm/rlm/dspy_contract.py`
  and its tests isolate private compatibility knowledge; a DSPy minor bump
  requires a contract review.
- `daytona==0.202.0` is exact because sandbox, interpreter, and Volume
  behavior are integration contracts. Validate with the Daytona unit lane and
  explicit live proofs before changing it.
- `fastapi[standard]==0.141.1` is exact for reproducible API behavior. Run
  OpenAPI and SSE contract checks after any bump.
- `alembic`, `pydantic`, `sqlalchemy`, `uvicorn`, and `mlflow` use bounded
  ranges in `pyproject.toml`; the lockfile is the installed truth.
- `gepa` is pinned to Git commit
  `0310bb7b4952d4695718f9f557e450fd6781301e` for the optimizer omni API. It is
  outside the normal release flow and should be revisited when the upstream
  API is released or DSPy's `gepa[dspy]` constraint moves.
- `litellm` is a transitive DSPy dependency with an explicit lower-bound
  override, not an application import. `urllib3`, `starlette`, and `gitpython`
  also have explicit security floors documented in `pyproject.toml`.

## Maintenance procedure

Run `uv lock` only as an intentional dependency change, inspect the resulting
`uv.lock` diff, and execute `make check`. For runtime changes also run the
Daytona snapshot checks; for API changes run `make api-sync` and
`make api-check`. Do not “freshen” the Git-pinned optimizer or DSPy minor line
without updating the corresponding contract tests and rationale.
