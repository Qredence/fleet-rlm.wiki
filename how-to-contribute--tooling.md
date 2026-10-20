# Tooling

The toolchain is uv, Ruff, ty, pytest, pre-commit, hatchling, and CircleCI. There is no Node
toolchain and no second language in the build.

Active contributors: Zachary Bensalem

## Make targets

| Target | Command | Purpose |
| --- | --- | --- |
| `make install-dev` | `uv sync --dev` | Runtime plus development dependencies |
| `make serve` | `uv run fleet serve` | Start the API |
| `make cli` | `uv run fleet --help` | Show client help |
| `make test` | `uv run pytest` | Non-live suite |
| `make lint` | `uv run ruff check` | Lint |
| `make format` | `uv run ruff format` | Rewrite formatting |
| `make format-check` | `uv run ruff format --check` | Check without rewriting |
| `make typecheck` | `uv run ty check` | Type-check `src/` |
| `make check-docs` | `uv run python scripts/check_docs.py` | Local documentation links |
| `make api-check` | `uv run python scripts/openapi_contract.py check` | OpenAPI contract drift |
| `make api-sync` | `uv run python scripts/openapi_contract.py generate` | Regenerate `openapi.yaml` |
| `make build` | `uv build` | Wheel and sdist |
| `make check` | tests + lint + format + types + docs + API + build | Non-live quality gate |
| `make check-security` | `uv export` + `pip-audit` | Dependency audit with the single `PYSEC-2026-2447` suppression |
| `make eval-dataset`, `make eval`, `make optimize SESSION=<id>` | `fleet eval` / `fleet optimize` | Live evaluation and optimization |

## uv

- `uv.lock` is the resolved reference. `[tool.uv].environments` covers macOS and Linux only; Windows
  is intentionally not locked.
- `override-dependencies` pins security floors for transitive packages (aiohttp, cryptography, idna,
  mako, gitpython, starlette, litellm, urllib3, multidict, werkzeug, sqlparse). Litellm is a DSPy
  transitive dependency; `src/` never imports it.
- Build backend is hatchling. The wheel packages `src/fleet_rlm`; the sdist includes `src`, `tests`,
  `config`, `docs`, `scripts`, `openapi.yaml`, and `CHANGELOG.md`.

## Ruff

- Line length 120. Selected rules: `F,E,W,I,N,B,UP,A,T20,ARG,RUF,SIM,LOG,D` with `D105`/`D107`
  ignored and Google pydocstyle convention.
- `T201` (print) is allowed only in `src/fleet_rlm/optimize/gepa.py` and
  `src/fleet_rlm/optimize/dataset.py`, which print operator-facing CLI output. Tests and scripts are
  exempt from docstring rules.
- The formatter owns quotes and trailing commas, so `Q` and `COM` are not selected.

## ty

`ty check` runs on `src/` only. Tests use duck-typed fakes and are not type-checked. Deprecated
symbols and unused ignore comments are errors.

## Scripts

| Script | Purpose |
| --- | --- |
| `scripts/check_docs.py` | Local markdown link validation (`make check-docs`) |
| `scripts/openapi_contract.py` | Generate or check `openapi.yaml` |
| `scripts/release_checks.py` | Release preflight, artifact verification, manifest, smoke |
| `scripts/run-tui.sh` | Run the terminal client locally |
| `scripts/verify_runtime_live.py` | Live runtime verification |
| `scripts/verify_gepa_live.py` | Live GEPA verification |

## pre-commit

`.pre-commit-config.yaml` runs hygiene hooks (large files, case conflicts, merge conflicts, EOF,
trailing whitespace, YAML), Ruff check and format, a local `ty-check` hook, and a local fast test
hook. Run `make precommit-run` or `uv run pre-commit run --all-files`.

## CI

CircleCI is the active pipeline: static checks, Python 3.11/3.13 full tests, Python 3.12 Smarter
Testing, package build and smoke, dependency audit, and the aggregate `quality` gate, plus guarded
release jobs. See [Development workflow](how-to-contribute--development-workflow).

## Related

- [Testing](how-to-contribute--testing)
- [Dependencies](reference--dependencies)
- [Development workflow](how-to-contribute--development-workflow)
