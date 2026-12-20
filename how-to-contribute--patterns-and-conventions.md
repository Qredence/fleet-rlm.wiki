# Patterns and conventions

Fleet-RLM keeps a small set of hard boundaries and verification habits. Most of them are enforced by configuration, tests, or scripts rather than convention alone. This page summarizes the repository rules in `AGENTS.md`, `frontend/README.md`, `SECURITY.md`, and the lint configuration.

## Repository-wide rules

- Use `uv` in `backend/` and `pnpm` in `frontend/`. Start services with `make dev-backend` and `make dev-frontend` from the root.
- Preserve unrelated tracked and untracked work. Check `git status --short` before changes.
- Reuse existing capabilities for the simplest complete change. Add abstractions, dependencies, or compatibility layers only for a demonstrated need.
- Remove superseded code when replacing it; keep public contracts stable unless the task changes them.
- Update documentation when behavior or ownership changes.
- Never weaken checks to pass.

## Backend conventions

- **Layering.** `lint-imports` enforces module layers and independence in `backend/pyproject.toml`. Only `fleet_rlm.interpreter` imports `daytona`; only `fleet_rlm.storage` imports the S3 SDK; FastAPI stays in the HTTP layer; HTTP routers are mutually independent; only `http.chat` and `http.turn` import `ui_stream`.
- **Typing and lint.** Ruff targets Python 3.13, line length 100, selects `E`, `F`, `I`, `B`, `UP`, plus async and ruff-specific rules. `ty check` runs with `error-on-warning = true` and treats blanket-ignore comments as errors.
- **Settings.** All environment configuration flows through the pydantic `Settings` class in `backend/src/fleet_rlm/config.py` with prefix `FLEET_`, `extra="ignore"`, and `hide_input_in_errors=True`. Shared deployments require distinct workspace and provider-admin bearer tokens.
- **Secrets.** `config.scrub_secrets` and regexes (`_SECRET_SCAN_RE`, `_LOG_SECRET_RE`) redact credentials in logs, traces, and evidence. Provider keys are encrypted at rest with Fernet using `FLEET_CREDENTIALS_ENCRYPTION_KEY`.
- **Transactions and locking.** Postgres owns durable state, root locks, and job admission. Keep transactions short, give concurrent tasks separate sessions, and use pooled connections at runtime and direct connections for migrations. Mutations lock the Session before its root Run (`SESSION_WRITE_LOCK`).
- **Streaming.** Chat streams AI SDK frames ending in raw `[DONE]`. Optimization streams named events. Preserve disconnect handling. Release database connections before yielding and commit final results before signaling success.
- **DSPy gates.** Use standalone DSPy `Predict` gates for Noul, Choice, and Score. Reserve `history`, `repl_entry`, `variables_info`, and `iteration` for DSPy itself.
- **Runtime isolation.** Enforce authorization and sandbox isolation. Keep model, database, and storage credentials on the host; sandboxes receive no host credentials.
- **Complexity ratchet.** `scripts/check_hygiene.py` compares per-function cyclomatic complexity and module ownership against the merge base; new violations fail `make check-hygiene`.

## Frontend conventions

- React 19, TypeScript, Tailwind v4, Base UI via local wrappers in `frontend/src/components/ui/`, lucide icons, motion for animation.
- **Design policy in lint.** `pnpm lint` runs `oxlint` and `check-lint.mjs` (wrapping `check-design.mjs`). It rejects new fixed JSX `style` values, literal palette colors, arbitrary typography classes, `transition-all`, and direct imports of covered Base UI primitives in product code. Use semantic tokens, component variants, and `weight-normal`/`weight-semibold` classes. Tests in `frontend/check-design.test.mjs` cover the policy.
- **Markdown.** Render through `frontend/src/components/Markdown.tsx`, which configures Streamdown and drops raw HTML, showing image descriptions instead of loading images.
- **DOM tests.** Vitest runs in Node; tests that render components opt into jsdom with `// @vitest-environment jsdom` and import `@/test/dom`. Query by role and label, and stub `fetch`.
- **API access.** All routes go through `createApi(token)` in `frontend/src/lib/api.ts`. The bearer token is kept in session storage.

## Writing style in documentation

- Explain the current behavior and cite the file that implements it.
- Use full repository-root paths in backticked inline references so links resolve.
- Prefer plain language over promotional phrasing.
- Keep terms consistent with `GLOSSARY.md`: *Session* in code, *thread* in the UI, *Turn* for one prompt/response, *Run* for execution nodes.

## Testing quick reference

| Scope | Command |
| --- | --- |
| All checks | `make check` |
| Backend | `cd backend && uv run --locked pytest` |
| Frontend | `cd frontend && pnpm test` |
| Hygiene | `make check-hygiene` |
| E2E browser spec | `cd frontend && pnpm e2e` (against live stack) |

See [Testing](how-to-contribute--testing) for suites and fixtures.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Tooling](how-to-contribute--tooling)
- [Security](security)
- [Systems overview](systems)
