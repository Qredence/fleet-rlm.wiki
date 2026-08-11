# Complexity hotspots

These measurements were collected on 2026-08-11 with newline counts from
tracked files. Large files deserve ownership review, focused tests, and
well-defined seams; size alone does not justify a split.

## Backend hotspots

- `src/fleet_rlm/daytona/workspace_agent.py` — 1,297 lines. It combines
  workspace-agent orchestration, generated sandbox-side helpers, and identity
  checks. Preserve the Workspace gateway and filesystem safety seam if this is
  decomposed.
- `src/fleet_rlm/daytona/interpreter.py` — 1,030 lines. It crosses the async
  host, sync interpreter, tool broker, and final-output boundary.
- `src/fleet_rlm/rlm/runner.py` — 1,017 lines. It reconciles callbacks,
  interpreter observations, trajectory output, child execution, and cleanup.
- `src/fleet_rlm/daytona/workspace_fs.py` — 981 lines. Provider-specific file
  semantics and CAS-like safeguards make this a high-risk refactor target.
- `src/fleet_rlm/config.py` — 948 lines. Configuration validation, profile
  resolution, and runtime policy errors should remain explicit if split.

## Tests and tooling hotspots

- `tests/unit/backend/daytona/test_workspace_memory.py` — 1,446 lines.
- `tests/live/backend/test_fleet_rlm_daytona_mvp.py` — 1,090 lines.
- `scripts/benchmarks/run_rlm_latency.py` — 1,086 lines.
- `scripts/live_daytona_tunnel_probe.py` — 1,021 lines.
- `tools/fleet-tui/src/generated/openapi.ts` — 1,873 lines, generated and
  therefore not a manual cleanup target.

## Safe next steps

Extract only after identifying a stable ownership boundary, then add focused
tests before moving code. Useful boundaries already exist in
`src/fleet_rlm/daytona/workspace_gateway.py`,
`src/fleet_rlm/daytona/interpreter_output.py`,
`src/fleet_rlm/chat/run_lifecycle.py`, and
`src/fleet_rlm/api/ui_stream.py`. Run the smallest relevant test lane before
the full `make check`.
