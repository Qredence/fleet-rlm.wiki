# Testing

Tests are pytest-based, split into non-live suites that CI always runs and live canaries that need
real external resources. The non-live suite covers behavior boundaries with fakes; it never proves
provider compatibility, sandbox connectivity, or measured quality.

Active contributors: Zachary Bensalem

## Configuration

From `pyproject.toml`:

- `minversion = "9.0"`, `pythonpath = ["src"]`, `testpaths = ["tests"]`, `addopts = ["-q"]`.
- `strict = true`: unknown markers, config, and parametrization IDs fail.
- `asyncio_mode = "strict"` with `pytest-asyncio`.

There is no coverage threshold configured. `coverage` is a development dependency used ad hoc, not
a gate.

## Suites

| Suite | Files | Lines | Covers |
| --- | --- | --- | --- |
| `tests/api/` | 4 | 1,239 | Routes, SSE, request/response contracts |
| `tests/engine/` | 4 | 779 | Programs, turn pipeline, delegation |
| `tests/lite/` | 12 | 2,954 | CLI, launcher, config, skills, session behavior |
| `tests/optimize/` | 7 | 2,658 | Scorers, GEPA, evaluation, evidence, datasets |
| `tests/sandbox/` | 7 | 1,815 | Manager, interpreter, transport, runtime |
| `tests/store/` | 3 | 510 | Store, migrations, turn commits |
| `tests/tui/` | 1 | 786 | Command table and rendering |
| `tests/ci/` | 1 | 156 | CI configuration contracts |
| `tests/` (root) | 2 | 440 | Cross-cutting boundary tests |

Totals: 41 test files and 11,337 lines against 46 source files and 14,238 lines, roughly 0.80 test
lines per source line.

## Run tests

```bash
uv run pytest -q tests/store/test_db.py     # focused
uv run pytest -q tests/sandbox              # one suite
make test                                   # complete non-live suite
```

Focused first, then the gate. `make check` adds lint, format, `ty`, docs, OpenAPI, and build checks.

## What to fake

- **DSPy LMs and predictors**: fakes at the call boundary, never a network call.
- **Daytona**: fake client/manager objects that record calls and return scripted results. Live
  sandbox behavior lives in explicitly authorized live runs.
- **MLflow**: fake trace/span objects shaped like the real ones; scorer tests construct trace trees
  directly.
- **PostgreSQL**: the store tests use fakes and SQL contract checks; a real database is an
  integration resource, not a CI dependency.

## Live vs non-live

`make test` and CI must not require Daytona, model-provider, database, or production credentials.
Live verification scripts exist in `scripts/` (`verify_runtime_live.py`, `verify_gepa_live.py`) and
runbooks in `docs/runbooks/` describe canary procedures. Live runs require explicit authorization and
disposable or approved resources.

## What unit tests do not establish

Passing tests is not evidence of provider compatibility, sandbox isolation, or a measured quality
improvement. GEPA promotion gates and live canaries carry that burden; see
[GEPA runner](systems--optimization--gepa-runner) and
[Evaluation canary](https://github.com/Qredence/fleet-rlm/blob/main/docs/runbooks/evaluation-canary.md).

## Related

- [Development workflow](how-to-contribute--development-workflow)
- [Debugging](how-to-contribute--debugging)
- [Tooling](how-to-contribute--tooling)
