# Cleanup opportunities

This page records actionable maintenance observations from a scan of the repository on 2026-12-20. Nothing here is a defect report; it is a short list of places where upkeep would help.

## Complexity and large files

The largest source files are concentrated in the optimization UI and a few backend modules:

| File | Lines | Notes |
| --- | ---: | --- |
| `frontend/src/components/optimization/RunFullDiffSheet.tsx` | 1,377 | Largest source file in the repository |
| `frontend/src/pages/OptimizationPage.test.tsx` | 1,116 | Test file |
| `frontend/src/components/optimization/LaunchOptimizationDialog.tsx` | 1,068 | |
| `backend/src/fleet_rlm/eval_metrics.py` | 1,010 | Many verifier variants in one module |
| `backend/src/fleet_rlm/http/optimizations.py` | 993 | Large router |
| `frontend/src/components/optimization/ProvidersSection.tsx` | 981 | |
| `backend/src/fleet_rlm/http/workspace.py` | 941 | Session, file, memory, refine, and Skill routes in one module |
| `backend/src/fleet_rlm/opt_datasets.py` | 933 | |
| `frontend/src/lib/api.ts` | 858 | |
| `frontend/src/components/agent/SessionWorkspace.tsx` | 852 | |
| `frontend/src/components/agent/SettingsDialogBody.tsx` | 845 | |
| `backend/src/fleet_rlm/llm_registry.py` | 823 | |

Recent history (Dec 2026) split some of these (`#882` split db/interpreter/opt_runner/optimize into packages, `#887` split RLM search and chat turn modules, `#922` split `RunInspectorPanel`). Continuing to split `backend/src/fleet_rlm/http/workspace.py` by domain and `backend/src/fleet_rlm/eval_metrics.py` by verifier family would match that direction. Both `scripts/check_hygiene.py` (Python cyclomatic complexity ratchet) and `frontend/check-lint.mjs` (complexity count ratchet vs merge base) already prevent new complexity above the baseline.

## Dead ends and unused code

- **No TODO/FIXME/HACK comments** were found in `backend/src`, `frontend/src`, or `scripts`, and `ruff` `F401`/`F841` passes cleanly on `backend/src`.
- **Frontend candidate unused modules.** A quick grep for `@/lib/<name>` imports found no references outside tests or wrappers for `frontend/src/lib/omit.ts`, `frontend/src/lib/popup.ts`, and `frontend/src/lib/surface-classes.ts`. Check whether they are imported through other paths before removing. `frontend/src/lib/icon-context.tsx`, `shape-context.tsx`, and `size-context.tsx` each have exactly one importer, which may be the design-system layer.
- **Legacy compatibility code** that is intentionally kept: `_LEGACY_INPUTS` alias handling for saved prompts without `project_instructions` in `backend/src/fleet_rlm/rlm.py`, `legacy_installed_files` migration support in `backend/src/fleet_rlm/skills.py`, `memory_fact` legacy review-label cleanup in `backend/src/fleet_rlm/memory.py`, and `backend/src/fleet_rlm/chatgpt_plan.py` legacy defaults import. Remove these only after the supported upgrade window closes.

## Working-tree artifacts

The checkout contains generated/evidence directories that are not part of the source: `backend/artifacts/` (~18 MB), `backend/mlruns/` (~15 MB), `backend/eval_datasets/` (tracked fixtures), and the untracked `.fleet-evidence/` directory (~2.5 MB+), plus `.ruff_cache`, `.pytest_cache`, `__pycache__`, and `frontend/test-results`. They are ignored by `.gitignore` (except tracked `eval_datasets`) but are worth cleaning locally when disk space matters.

## Documentation drift points

- `docs/PRD/PROGRESS.md` and `docs/PRD/PROJECT-CONTEXT-EVALUATION.md` describe live project-reuse studies with dated results; they are long and partly historical. Treat them as investigation records rather than current reference.
- `docs/runbooks/operating-fleet-rlm.md` "Open operational checks" lists pending rollout checks (hosted runtime, browser, cleanup, two-worker contention, binary-derived tool output, optimizer duplication). Those are the active backlog for release readiness.
- `docs/daytona-v2-migration.md` release gates reference five repetitions per real-model workflow; those checks remain open.

## Dependency freshness

See [Dependencies](reference--dependencies) for current versions. Notable items:

- **DiskCache 5.6.3** remains a DSPy dependency and carries advisory GHSA-w8v5-vhqr-4h9v with no patched version from GitHub; DSPy's restricted deserializer mitigates the risk for DSPy's own cache (`SECURITY.md`).
- Backend and frontend dependencies updated in grouped Dependabot PRs in December 2026 (for example `#911`, `#914`, `#916`, `#917`), so the lockfiles are recent rather than stale.
- The sandbox image also updates on a separate cadence via `backend/snapshot/requirements.in` / `requirements.lock`; remember to rebuild the Daytona image when those change (`SECURITY.md` notes pypdf/PyYAML updates requiring an image rebuild).

## Churn hotspots (last 90 days)

High-churn files in the last 90 days include `backend/tests/test_phase3_api.py`, `backend/src/fleet_rlm/cli.py`, `backend/tests/test_phase2_engine.py`, `CHANGELOG.md`, `backend/src/fleet_rlm/config.py`, `.circleci/config.yml`, `backend/src/fleet_rlm/optimize/`, `frontend/src/lib/api.ts`, and `frontend/src/components/optimization/`. Older high-churn paths (`ARCHITECTURE.md`, `openapi.yaml`, `backend/src/fleet_rlm/`, `tests/`) reflect the Nov–Dec restructuring and no longer exist in that layout. See [By the numbers](by-the-numbers) for the full table.

## Related pages

- [By the numbers](by-the-numbers)
- [Reference: Dependencies](reference--dependencies)
- [Development workflow](how-to-contribute--development-workflow)
- [Tooling](how-to-contribute--tooling)
