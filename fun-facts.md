# Fleet RLM fun facts

- The current history spans **2026-02-06 to 2026-08-11** and contains 2,365
  commits on `HEAD`.
- Python dominates the measured implementation and test surface: 98,361 of
  113,343 measured lines.
- The longest tracked file is the generated OpenAPI client contract,
  `tools/fleet-tui/src/generated/openapi.ts`, at 1,873 lines. It is generated
  by the API synchronization workflow rather than hand-maintained.
- The largest backend implementation file is
  `src/fleet_rlm/daytona/workspace_agent.py` at 1,297 lines. The largest
  runtime files are `src/fleet_rlm/daytona/interpreter.py` at 1,030 lines and
  `src/fleet_rlm/rlm/runner.py` at 1,017 lines.
- The repository uses a required TOML policy in `config/fleet.toml`; ambient
  profile selectors are deliberately not authoritative.
- `dspy` is constrained to the 3.3 line, Daytona is exactly `0.202.0`, and
  FastAPI is exactly `0.141.1`. The optimizer has a deliberate Git-pinned
  `gepa` override because its omni API is not supplied by the lock's DSPy
  constraint.
- The current source scan found no TODO, FIXME, HACK, or XXX markers under
  `src/`, `tests/`, `scripts/`, or `tools/fleet-tui/`. The three tracked TODO
  markers are maintenance reminders in `Makefile`, all about removing
  security-audit suppressions after upstream fixes.
- Bot and agent identities authored 196 of the 2,365 commits reachable from
  `HEAD`. This is intentionally reported as attribution, not as a measure of
  contribution or review quality.
- The maintained client is a terminal UI. The old web frontend, legacy
  `/api/v1`, and WebSocket surfaces are history, not current product paths.

See [the measurements](by-the-numbers) and [the migration context](background--migration-context)
for the evidence behind these details.
