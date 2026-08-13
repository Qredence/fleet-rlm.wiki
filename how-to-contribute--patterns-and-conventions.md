# Patterns and conventions
Active contributors: Zachary BENSALEM

How code in this repository is organized and written. The closest `AGENTS.md` (root, `src/fleet_rlm/AGENTS.md`, `tools/fleet-tui/AGENTS.md`, `scripts/AGENTS.md`) is authoritative per-directory; this page distills the cross-cutting conventions.

## Repository structure

```text
src/fleet_rlm/       # the sole Python backend package
  api/               # routes, schemas, SSE projection, OpenAPI
  chat/              # Turn coordination, lifecycle, claims, post-commit memory
  rlm/               # DSPy signature, runner, events, recursive calls
  daytona/           # exclusive Daytona SDK boundary
  sessions/          # Session/Turn domain + committed history
  files/, artifacts/ # attachments, workspace tools, artifact publication
  skills/            # bundled catalog + progressive loading
  persistence/       # SQLAlchemy models + repositories
  observability/     # MLflow tracing + failure diagnostics
  composition/       # runtime wiring (daytona, testing)
  cli/               # fleet CLI supervisor + doctor
  optimization/      # offline GEPA signature-optimization lane
tools/fleet-tui/     # pi-tui terminal client (TypeScript)
scripts/             # maintenance, validation, benchmark scripts
config/fleet.toml    # runtime policy and profiles
tests/               # unit, contracts, e2e, live
migrations/          # Alembic schema evolution
```

## Backend conventions

- **Routes are HTTP translators.** They retrieve runtime modules through aliases in `src/fleet_rlm/api/dependencies.py` and never construct stores, engines, LMs, or provider clients.
- **Composition owns wiring.** FastAPI lifespan installs exactly one complete runtime inventory; routes read it through dependency aliases. Only the Skills discovery route may recreate its static in-memory catalog fallback.
- **Domain repositories apply pure policy.** In-memory and SQL Run stores share one `transition_claim()` operation; only facades own locks, `AsyncSession`s, and transactions.
- **Fail closed.** Provider and transport failures use closed public messages, never raw `str(exc)`, stack traces, credentials, or Daytona/provider internals.
- **Sanitize at the boundary.** `src/fleet_rlm/rlm/sanitize.py` and the observability layer scrub credentials from events and traces.
- **Daytona SDK imports stay in `daytona/`.** `scripts/check_codebase_tree.py` enforces this mechanically, along with the route-injection boundary and nested-ternary clarity.
- **Generated contracts are owned by `make api-sync`.** Never hand-edit `openapi.yaml`, `tools/fleet-tui/src/generated/openapi.ts`, or `fleet-ui-chunk-validation.ts`; run `make api-check` after any HTTP contract change.
- **Alembic owns live schema.** `create_tables` is restricted to explicit SQLite test/local helpers.
- **Do not add** `/api/v1`, WebSocket execution, legacy-backend paths, auth, or ambient environment aliases.

## Python style

- `uv` for everything: `uv run ...` instead of bare `python3` or `python`.
- Ruff enforces F/E/W/I/N/B/UP/A/Q/T20/ARG/RUF/SIM/LOG rule families, line length 120, double quotes, Google-style docstrings (pydocstyle convention, enforced once D is enabled).
- Type checking with `ty` (`make typecheck`); `src/fleet_rlm` is typed (`py.typed`).
- Scripts follow `main(argv=None) -> int` + `argparse` and exit via `raise SystemExit(main())`; errors go to `sys.stderr`.
- Sibling imports across `scripts/benchmarks/` and `scripts/optimize/` use the repo-root `sys.path` bootstrap; shared judge definitions live only in `scripts/benchmarks/judges.py`.
- Credentialed scripts load `.env` with `dotenv.load_dotenv(..., override=False)` so process exports still win.

## TypeScript style (TUI)

- All state mutations go through `store.dispatch` with pure reducers; no direct mutation.
- One client protocol: the AI SDK UI v1 stream; `fleet-turn-stream.ts` enforces one start, one terminal, `[DONE]` last.
- API errors use `FleetApiError` with `status`, `correlationId`, `code`.
- Biome for lint/format, Vitest for tests, `tsc --noEmit` for typecheck.
- Tests live beside their source level: `src/tests/` or `src/tui/tests/`.

## Error handling

- Malformed request bodies fail as ordinary HTTP errors before the stream opens.
- Post-stream failures emit closed `error` + `finish` chunks; a failed commit advances no history and releases owned resources.
- The interpreter returns bounded corrective feedback on recoverable mistakes; a second consecutive identical no-progress repeat raises `RunNoProgressError` and terminates the Turn.
- Memory and file mutations fail closed on unsafe paths, oversized inputs, or torn files, and never silently destroy prior content.

## Commit and validation workflow

- Use the default branch `dev-0.7` for the current Codex Cloud delivery sequence; never `main` or `master` for that work.
- Run the full gate before commits when required: `make check`, `make check-security`, `make build-release`, `make check-release`, `git diff --check`.
- Do not amend commits already pushed; use narrow follow-up commits.
- Run `make check-docs` when docs, commands, Codex config, generated contracts, or scripts change.
- Keep credentials and tokens out of the repository.

See [Development workflow](how-to-contribute--development-workflow) and [Tooling](how-to-contribute--tooling) for the concrete cycle.
