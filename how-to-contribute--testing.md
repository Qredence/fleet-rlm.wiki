# Testing

Fleet-RLM tests the backend with pytest (heavy mocking of Daytona, object storage, and model calls), the frontend with Vitest (Node by default, jsdom opt-in), and browser flows with Playwright against a live stack. This page explains how the suites are organized and how to run and extend them.

## Backend tests

Run from `backend/`:

```bash
uv run --locked pytest              # full suite
uv run --locked pytest tests/test_phase3_api.py -k chat   # one file or pattern
```

Configuration lives in `backend/pyproject.toml` under `[tool.pytest.ini_options]`: `testpaths = ["tests"]`, `asyncio_mode = "auto"`, and function-scoped event loops. Tests are in `backend/tests/`:

| File | Focus |
| --- | --- |
| `backend/tests/test_phase1_locking.py` | Postgres single-writer locks, migration/revision fences, reaping |
| `backend/tests/test_phase2_engine.py` | Turn engine, workspace staging and reconciliation, artifact publication, interpreter lifecycle |
| `backend/tests/test_phase3_api.py` | HTTP routes, chat streaming, disconnect/replay, rejected publication, Settings, Skills, providers |
| `backend/tests/test_phase5_optimize.py` | Optimization control plane, datasets, job admission, promotion/rollback |
| `backend/tests/test_projects.py` | Project catalog, revisions, publication races, policy, project Skills, cleanup |
| `backend/tests/test_cli.py` | `fleet-rlm` CLI commands and onboarding |
| `backend/tests/test_onboarding.py` | Guided setup steps and `.env` writing |
| `backend/tests/test_maintenance.py` | `import-installed-skills`, `resume-session-deletes`, cleanup commands |
| `backend/tests/test_chatgpt_plan.py` | Local ChatGPT plan OAuth, tokens, model defaults |
| `backend/tests/test_llm_registry.py` | Provider registry encryption, SSRF guard, model discovery |
| `backend/tests/test_gate_calibration.py` | Gate calibration state reporting |
| `backend/tests/test_optimization_db_schema.py` | Optimization tables, partial unique indexes, Neon endpoint behavior |
| `backend/tests/test_optimization_ui_api.py` | Optimization UI API responses and SSE events |
| `backend/tests/test_skill_workflow_fixtures.py` | Offline project fixture, verifiers, negative controls |
| `backend/tests/test_volume_storage.py` | Daytona dataset volume storage adapters |

Opt-in live tests are gated by environment variables and skip by default:

- `FLEET_TEST_ISOLATED_DB=1` enables isolated-database project publication tests in `backend/tests/test_projects.py`.
- `FLEET_TEST_NEON_ENDPOINT` enables real Neon endpoint checks in `backend/tests/test_optimization_db_schema.py`.
- Staging live checks use `FLEET_RUN_PHASE2_LIVE=1` with `scripts/fleet_workflow_baseline.py`.

### Test patterns

- **Database.** Model calls run against real Postgres in CI's Neon smoke or locally disposable databases; otherwise tests stub repository functions or use transaction/rollback helpers. Locking tests exercise actual SQL uniqueness and advisory behavior where available.
- **External services.** Daytona, object storage, and LM calls are replaced with local doubles/fakes. Provider tests assert that credentials are not echoed.
- **SSE.** HTTP tests read `EventSourceResponse` frames and verify disconnect, replay, buffered terminal frames, and rejected publication.
- **Secrets.** `evidence_secrets` and redaction behavior are tested against representative secret strings.

## Frontend tests

Run from `frontend/`:

```bash
pnpm test          # vitest run
pnpm typecheck     # tsc --noEmit for app + node configs
pnpm lint          # oxlint + check-lint.mjs (design policy)
pnpm build         # tsc -b && vite build
```

- Unit tests are colocated as `frontend/src/**/*.test.ts` / `*.test.tsx` (30 files, 184 tests). `frontend/src/lib/api.test.ts`, `chat-stream.test.ts`, `chat-fetch.test.ts`, `messages` parsing, `file-tree.test.ts`, `workspace-browser.test.ts`, `use-session-chat.test.ts`, `settings-draft.test.ts`, and component tests for `SessionWorkspace`, `ChatComposer`, `MessageParts`, `FilePreview`, `RunInspectorPanel`, `OptimizationPage`, `ProjectPage`, `Markdown`, `AppSidebar`.
- Vitest runs in Node by default. Interactive component tests start with `// @vitest-environment jsdom` and import `@/test/dom`, which cleans up and stubs missing layout APIs.
- Query by role and label with Testing Library and stub `fetch` per test.
- `frontend/check-design.test.mjs` tests the lint policy itself (`pnpm test check-design.test.mjs`).
- `pnpm e2e` runs `frontend/e2e/project-workspace.spec.ts` with Playwright against a live stack (default `http://localhost:5173`; override with `FLEET_E2E_URL`). It is not part of Vitest and excluded in `vite.config.ts`.

## What to extend

- Backend HTTP behavior → `backend/tests/test_phase3_api.py` (or the matching phase file). Add cases for error statuses and streaming framing.
- Turn engine and artifact staging → `backend/tests/test_phase2_engine.py`.
- Persistence/locks → `backend/tests/test_phase1_locking.py` or `test_projects.py`.
- Optimization → `backend/tests/test_phase5_optimize.py`, `test_optimization_ui_api.py`, `test_optimization_db_schema.py`.
- Frontend behavior → colocate a `.test.tsx` near the component or add to the existing page test.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Tooling](how-to-contribute--tooling)
- [Debugging](how-to-contribute--debugging)
- [Deployment](deployment) (CI and Neon smoke)
