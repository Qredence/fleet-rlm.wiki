# Development workflow

The loop is: sync dependencies, change code with tests, run focused checks, run the non-live gate,
open a pull request, let CI confirm the aggregate `quality` status, merge.

Active contributors: Zachary Bensalem

## Setup

```bash
uv sync --dev
cp .env.example .env
uv run fleet --help
```

Python 3.11–3.13 is required (`requires-python = ">=3.11,<3.14"` in `pyproject.toml`). Full runtime
work needs PostgreSQL, Daytona, and model-gateway credentials; the non-live gate needs none of them.

## Cycle

1. **Read before writing.** Each subsystem page in [Systems](systems) names its entry
   files and integration points.
2. **Branch and code.** Follow [Patterns and conventions](how-to-contribute--patterns-and-conventions). Add
   regression tests for behavior changes.
3. **Run focused checks.** `uv run pytest -q tests/<area>/<file>.py`, then `make lint`,
   `make format-check`, `make typecheck` as needed.
4. **Run the gate.** `make check` runs the non-live suite plus lint, format check, `ty`, docs link
   checks, OpenAPI contract check, and a package build.
5. **Document.** Public behavior changes update `docs/`; API changes update `openapi.yaml` with
   `make api-sync`; docs-only changes run `make check-docs` and `git diff --check`.
6. **Open a PR.** Conventional prefix, behavior summary, validation list, unverified integrations
   called out.
7. **Merge.** CI must show the aggregate `quality` status. Do not push or publish without explicit
   authorization.

## CI shape

CircleCI owns the non-live pipeline (`.circleci/config.yml`):

| Job | What it does |
| --- | --- |
| `install-uv` / `setup-python` / restore caches | Locked dependency installation |
| `static-checks` | Ruff lint, format check, `ty`, docs links, OpenAPI contract |
| `test-python` on 3.11 and 3.13 | Complete non-live suite |
| `list-smarter-tests` + impacted run on 3.12 | CircleCI Smarter Testing test-impact selection; full suite on `main` and for dependency/test/config changes |
| `package-check` | Build distributions, verify, smoke-test the wheel |
| `security` | Locked dependency audit; the only suppression is `PYSEC-2026-2447` for transitive `diskcache==5.6.3` |
| `quality-gate` | Required aggregate status named `quality` |

The Python 3.14 probe is manual and informational (`run_python314=true`), because Fleet supports
`>=3.11,<3.14`. GitHub Actions is retired for the quality workflow; CircleCI is the active pipeline.

## Releases

Releases are operator-triggered on `main` only. The pipeline requires `run_release=true`,
`release_version` matching `pyproject.toml`, and `release_sha` equal to the full source commit. It
runs the quality gate and dependency audit, verifies version, SHA, and branch, builds the wheel and
sdist once, records SHA-256 checksums, publishes to TestPyPI through CircleCI OIDC, downloads and
verifies the TestPyPI wheel, then publishes the same checksummed files to PyPI and creates the
versioned GitHub release.

Trusted publishing contexts (`fleet-testpypi-trusted-publishing`, `fleet-pypi-trusted-publishing`,
`fleet-github-release`) are configured once in CircleCI and PyPI. Long-lived PyPI tokens are not
used. A bad release is yanked and followed by a new version; there is no automated rollback path.

## Related

- [Testing](how-to-contribute--testing)
- [Tooling](how-to-contribute--tooling)
- [Deployment](deployment)
