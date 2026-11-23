# Cleanup opportunities

The runtime cutover left some contributor-facing material behind. These are concrete places to update alongside future documentation or QA work.

| Area | Evidence | Next step |
| --- | --- | --- |
| Security policy version and routing | `SECURITY.md` points to the former root package layout, calls 0.10.x the current line, and says the API has no caller authentication. `backend/pyproject.toml` declares 0.14.0, and `backend/src/fleet_rlm/api.py` implements optional bearer authentication. | Keep the disclosure instructions, but refresh the version and deployment guidance against [Security](security). |
| Phase plan versus current API | `docs/phases/PHASE-3-FASTAPI.md` records the original seven-endpoint plan. `backend/src/fleet_rlm/api.py` now also includes settings, model catalog, memory review, and skill installation routes. | Label the plan as historical and point integration work to the current [Endpoints](api--endpoints). |
| API change surface | `backend/src/fleet_rlm/api.py` contains the routing, settings merge, and Turn orchestration. It is a large change surface even when a feature touches only one route. | Keep the boundaries explicit in tests before considering a module split. See [Patterns and conventions](how-to-contribute--patterns-and-conventions) and the [churn snapshot](by-the-numbers). |
