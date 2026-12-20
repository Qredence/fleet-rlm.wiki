# Dependencies

Fleet-RLM has two dependency trees (`backend/` with `uv.lock`, `frontend/` with `pnpm-lock.yaml`) plus a separate sandbox image lock (`backend/snapshot/requirements.lock`). This page lists the direct dependencies as declared in `backend/pyproject.toml`, `frontend/package.json`, and `backend/snapshot/requirements.in`.

## Backend (`backend/pyproject.toml`)

Python `>=3.13,<3.15`; package version `0.16.0`; build backend `hatchling`.

| Package | Requirement | Locked (2026-12-20) | Role |
| --- | --- | --- | --- |
| `fastapi[standard]` | `>=0.165.0` | 0.165.0 | HTTP API, SSE (`fastapi.sse`), request validation |
| `httpx` | `>=0.28.0` | 0.29.0 | Provider probing and HTTP clients |
| `dspy` | `==3.5.0` | 3.5.0 | `dspy.RLM`, `Noul`, `Choice`, `Score`, GEPA, ReAnchor |
| `gepa` | `>=0.1.4,<0.2` | 0.1.4 | Prompt optimization |
| `pillow` | `>=13.0.0,<14` | 13.x | Image handling |
| `daytona[otel]` | `==2.15.0` | 2.15.0 | Daytona v2 sandbox SDK |
| `boto3` | `>=1.43.0,<2` | 1.45.2 | S3-compatible object storage |
| `sqlalchemy[asyncio]` | `>=2.1.9` | 2.1.9 | Async ORM/models |
| `alembic` | `>=1.20.1` | 1.20.1 | Migrations |
| `psycopg[binary]` | `>=3.3.9` | 3.3.x | Postgres driver |
| `pydantic-settings` | `>=2.16.3` | 2.16.4 | `Settings` env configuration |
| `python-dotenv` | `>=1.2` | 1.2.x | `.env` loading in CLI serve/onboarding |
| `rich-toolkit` | `>=0.20,<0.21` | 0.20.x | CLI progress and prompts |
| `typer` | `>=0.29` | 0.29.4 | `fleet-rlm` CLI |
| `pyyaml` | `>=6.0.2` | 6.0.x | SKILL.md frontmatter |
| `mlflow` | `>=3.18.0` | 3.18.1 | Trace capture and experiments |
| `cryptography` | `>=50.0.2` | 50.0.2 | Fernet encryption for provider keys |
| `pyjwt[crypto]` | `>=2.10` | 2.15.1 | ChatGPT plan token handling |

Dev group (`[dependency-groups]`):

| Package | Requirement | Locked | Role |
| --- | --- | --- | --- |
| `pytest` | `>=8.3.0` | 9.2.0 | Test runner |
| `pytest-asyncio` | `>=0.25.0` | 0.25.x | Async tests (`asyncio_mode = "auto"`) |
| `ruff` | `>=0.9.0` | 0.17.7 | Lint and format |
| `import-linter` | `>=2.1` | 2.17 | Layer and independence contracts |
| `ty` | `>=1.1.0` | 1.4.0 | Type checking |

The lockfile contains 155 resolved packages. `uv sync --locked --python 3.13` installs; CI runs tests on Python 3.13 and 3.14.

Known advisory: `diskcache` 5.6.3 is a transitive DSPy dependency with GHSA-w8v5-vhqr-4h9v and no patched release; `SECURITY.md` explains the restricted deserializer mitigation and cache directory requirements.

## Frontend (`frontend/package.json`)

25 runtime dependencies and 13 dev dependencies; Node 26.13.1, pnpm 12.23.0.

**Runtime:** `react` 19.3.1, `react-dom` 19.3.1, `react-router` 8.5.5, `ai` 7.1.9, `@ai-sdk/react` 4.0.205, `streamdown` 2.8.3 with `@streamdown/code`, `@streamdown/math`, `@streamdown/mermaid`, `@streamdown/cjk` (Markdown rendering), `@base-ui/react` 1.9.0, `shadcn` 4.24.1, `class-variance-authority` 0.7.1, `cn` 0.5.2, `tailwindcss` 4.3.5 + `@tailwindcss/vite`, `tw-animate-css`, `lucide-react` 1.93.0, `motion` 15.0.3, `@tanstack/react-table` 9.3.1, `react-resizable-panels` 4.27.4, `katex` 0.19.1, `pdfjs-dist` 6.5.438, `@fontsource-variable/inter` 5.3.2, `@shadcn/react` 0.3.1.

**Dev:** `typescript` ~7.0.2, `vite` ^8.4.4, `@vitejs/plugin-react` ^6.3.1, `vitest` ^5.1.2, `jsdom` ^31.3.0, `@testing-library/react` ^16.3.3, `@testing-library/dom` ^10.4.2, `@testing-library/user-event` ^14.6.15, `oxlint` ^1.98.0, `@playwright/test` 1.66.0, `@types/react` 19.3.4, `@types/react-dom` 19.3.0, `@types/node` 26.6.12.

## Sandbox image (`backend/snapshot/requirements.in`)

Compiled to a hashed Linux amd64 Python 3.13 lock (`requirements.lock`) and installed into the Daytona image by `backend/snapshot/Dockerfile`. Pinned runtime packages include `dspy==3.5.0`, `gmpy2`, `matplotlib`, `mpmath`, `numpy`, `openpyxl`, `pandas`, `pillow`, `pyarrow`, `python-docx`, `python-pptx`, `pypdf`, `scipy`. The Dockerfile also installs LibreOffice (Calc/Impress/Writer), Liberation fonts, poppler-utils, and Tesseract OCR (English), removes pip in favor of `uv pip install`, and copies `backend/skills/` to read-only `/opt/skills`.

Refresh command (from `docs/runbooks/operating-fleet-rlm.md`):

```bash
uv pip compile backend/snapshot/requirements.in --python-version 3.13 \
  --python-platform x86_64-unknown-linux-gnu --generate-hashes \
  --only-binary :all: -o backend/snapshot/requirements.lock
```

## Dependency policy and updates

- Backend and frontend updates arrive through Dependabot grouped pull requests (`.github/dependabot.yml`; examples `#911`, `#914`, `#916`, `#917` in December 2026). `.circleci/smoke-wheel.sh` verifies the installed wheel after changes.
- Python is capped `<3.15`; CI tests both 3.13 and 3.14.
- The sandbox image pins its own lock and must be rebuilt and rolled out separately; the backend warns when `FLEET_DAYTONA_IMAGE` names another version.

## Related pages

- [Cleanup opportunities](cleanup-opportunities)
- [Security](security)
- [Deployment](deployment)
- [Tooling](how-to-contribute--tooling)
