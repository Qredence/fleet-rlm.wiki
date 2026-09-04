# Dead ends

Candidates that survived verification with `rg` across `src/`, `tests/`,
`scripts/`, `migrations/`, and the `Makefile`. One candidate that turned out
to be live is listed at the end with the verdict flipped.

## `SkillRow` SQL model

- Where: `src/fleet_rlm/persistence/models.py` line 233 (`class SkillRow`).
- What: a `fleet_skills` table row for a persisted Skill catalog.
- Why it appears dead: the model's own docstring says "Retained SQL row; the
  active bundled runtime catalog is in memory." References are limited to the
  model definition, the canonical Alembic baseline
  (`migrations/versions/019f5b3c96bd_canonical_coordinated_turn_baseline.py`),
  and a schema test
  (`tests/unit/backend/test_session_schema.py`). No repository under
  `src/fleet_rlm/persistence/repositories/` reads or writes the table, and
  `create_app()` serves the Skill catalog from an in-memory bundle.
- Caveat: the table is part of the frozen Alembic baseline, so removing the
  row class requires a deliberate migration decision, not just a code delete.

## `utility_lm` model role

- Where: `src/fleet_rlm/rlm/program.py` lines 18 and 31 (`utility_lm`
  field on `RLMModelBundle`, default `None`).
- What: a third model slot alongside `root_lm` and `sub_lm`.
- Why it appears dead: nothing in `src/` ever passes a non-`None` value.
  `src/fleet_rlm/runtime/daytona/run_environment.py` and
  `src/fleet_rlm/optimization/routing.py` construct the bundle with root and sub
  models only, and the only test mention
  (`tests/unit/backend/rlm/test_program_factory.py:42`) asserts that
  `bundle.utility_lm is None`.
- Caveat: removing the field touches the bundle's public shape; it is cheap
  to keep and plausible the role was reserved for a planned utility-model
  feature. Flag for removal only if no roadmap item claims it.

## `scripts/deployment_observability.py`

- Where: `scripts/deployment_observability.py`.
- What: a helper that inspects deployment observability inputs.
- Why it appears dead: a repo-wide search
  (`rg deployment_observability`) finds exactly one reference, its own row in
  `scripts/README.md`. It is not invoked by the `Makefile`, any CI workflow,
  or any other script.
- Caveat: it is documented in `scripts/README.md`, so it may be a
  deliberately manual operator tool rather than true dead code. Orphan status
  applies only to automation.

## Verified not dead

- File-size candidates from an earlier draft (large modules under `src/fleet_rlm/daytona/` and `src/fleet_rlm/rlm/`) were checked and are all referenced by live turn paths; see [Complexity hotspots](cleanup-opportunities--complexity-hotspots) instead.
- All `RLMModelBundle` consumers listed above were spot-checked for zero-importer status before writing this page; none were orphaned.

Related: [Systems: persistence](systems--persistence) covers the
repository layer that never adopted `SkillRow`.
