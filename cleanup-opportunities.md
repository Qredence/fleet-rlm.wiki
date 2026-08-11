# Cleanup opportunities

The current repository is intentionally feature-rich, but several maintenance
areas are concrete and bounded. These are opportunities, not claims that the
architecture is wrong.

## Current priorities

1. Keep the largest Daytona, RLM, and live-test files under review before
   adding more responsibilities. See [complexity hotspots](cleanup-opportunities--complexity-hotspots).
2. Revisit dependency pins and security overrides deliberately, especially the
   Git-pinned GEPA optimizer dependency. See [dependency freshness](cleanup-opportunities--dependency-freshness).
3. Remove the three Makefile security-suppression TODOs when the named upstream
   fixes land. See [TODOs and FIXMEs](cleanup-opportunities--todos-and-fixmes).
4. Preserve generated-file ownership and run API/TUI drift checks after schema
   changes.

## What is not a cleanup target

The source scan on 2026-08-11 found no TODO, FIXME, HACK, or XXX markers in
`src/`, `tests/`, `scripts/`, or `tools/fleet-tui/`. Removed frontend,
WebSocket, `/api/v1`, and compatibility runtime surfaces should not be
reintroduced as cleanup work.
