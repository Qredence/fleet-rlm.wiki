# Cleanup opportunities

Where the fleet-rlm codebase carries avoidable weight: oversized modules worth splitting and dependency pins worth understanding or revisiting. This is a scan of candidates, not a roadmap.

## Summary of findings

- **Zero debt markers.** `grep -rn -E 'TODO|FIXME|HACK' --include='*.py' --include='*.ts' src tools/fleet-tui/src scripts | grep -v generated | wc -l` returns 0. The repo keeps no deferred-work comments in maintained code; cleanup here is about structure and dependencies, not unfinished business.
- **Complexity concentrates at the boundaries.** The largest Python files are all integration seams: Daytona provider adapters (`daytona/session_manager.py`, `workspace_agent.py`, `workspace_fs.py`, `interpreter.py`, `http_broker.py`), Turn persistence (`persistence/repositories/turns.py`), the RLM runner and DSPy contract, and Turn settlement (`chat/turn_coordinator.py`, `chat/turn_lifecycle.py`). See [complexity hotspots](cleanup-opportunities--complexity-hotspots).
- **Exact pins with documented rationale.** Three runtime dependencies are pinned exactly (`dspy`, `fastapi`, `daytona`), each with an inline comment in `pyproject.toml`, and a watchdog CI job guards the DSPy pin. Eight uv override floors exist purely to clear CVEs. See [dependency freshness](cleanup-opportunities--dependency-freshness).

## Dead ends spotted during the scan

- The `integration` pytest marker is declared in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/pyproject.toml` (line 174), but there is no `tests/integration/` directory on disk; tests are organized by marker rather than by folder.
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/docs/superpowers/plans/` holds dated planning notes (for example `2026-07-23-turn-claim-seam.md`); these are historical scratch, not living documentation.
- Root `CONTEXT.md` overlaps with `CONTEXT-MAP.md` and the docs tree; candidates for consolidation.

## Related

- [Background](background) for why the architecture looks like this, which shapes what is safe to split
- [Dependencies](cleanup-opportunities--dependency-freshness) and [complexity hotspots](cleanup-opportunities--complexity-hotspots)
