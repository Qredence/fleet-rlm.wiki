# Cleanup opportunities

The 0.14 runtime cutover left some contributor-facing documentation and QA configuration behind, alongside a few large source modules worth keeping an eye on. A scan of all tracked source files found zero `TODO`, `FIXME`, `HACK`, or `XXX` comments.

| Area | Evidence | Next step |
| --- | --- | --- |
| QA skill configuration | `.factory/skills/qa/config.yaml` and sibling QA skills still reference the retired `src/fleet_rlm/` layout, `uv run fleet web`, `DATABRICKS_TOKEN`, and `openapi.yaml`. | Update the QA skills to target `backend/src/fleet_rlm/`, `frontend/`, `make dev-backend`, and `make dev-frontend`, or mark them retired. |
| Security policy version and routing | `SECURITY.md` points to the former root package layout, calls 0.10.x the current line, and says the API has no caller authentication. `backend/pyproject.toml` declares 0.14.0, and `backend/src/fleet_rlm/api.py` implements optional bearer authentication. | Keep the disclosure instructions, but refresh the version and deployment guidance against [Security](security). |
| Phase plan versus current API | `docs/phases/PHASE-3-FASTAPI.md` records the original seven-endpoint plan. `backend/src/fleet_rlm/api.py` now also includes settings, model catalog, memory review, and skill installation routes. | Label the plan as historical and point integration work to the current [Endpoints](api--endpoints). |
| Complexity hotspots | `backend/src/fleet_rlm/api.py` (1,327 lines), `backend/src/fleet_rlm/optimize.py` (996 lines), `frontend/src/hooks/use-fluid-hover.ts` (820 lines), and `frontend/src/components/agent/SettingsDialogBody.tsx` (694 lines) carry concentrated logic across routes, optimization targets, and UI forms. | Keep the module boundaries explicit in tests before splitting routes or form sections. See [Patterns and conventions](how-to-contribute--patterns-and-conventions) and the [churn snapshot](by-the-numbers). |
