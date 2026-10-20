# Artifacts and evidence

Artifacts are files under `artifacts/` produced by a Turn. Evidence is what the host observed while
that Turn ran. Fleet keeps them separate on purpose: a model can claim anything, so scoring reads
receipts.

Active contributors: Zachary Bensalem

## Artifacts

- Live on the Session's Daytona Volume under `artifacts/`, promoted with provenance when produced by
  a child sandbox.
- The public `artifacts` list from `GET /sessions/{id}/files` is the Session inventory, including
  retained files. It is not the same as "files changed during this Turn."
- `artifact_changes` compares pre-Turn digests with bounded host-collected evidence. Entries
  distinguish created, modified, retained, and deleted content. Incomplete evidence leaves unobserved
  inputs unknown.
- Unchanged bytes cannot prove a new write.

## Evidence collected by the host

| Evidence | Produced by | Meaning |
| --- | --- | --- |
| `lm_calls` | budget accounting in `src/fleet_rlm/sandbox/manager.py` | Shared budget units, including routing and Skill decisions; not visible model request count |
| `budget_breakdown` | same | `generation_query`, `routing`, `skill_selection`, `other_decisions`; values sum to `lm_calls` |
| `sandbox_errors` | interpreter/result mapping | Remote Python failures |
| `submit_rejections` | `src/fleet_rlm/sandbox/interpreter.py` | Blocking host rejections of `SUBMIT` |
| Skill invocation receipts | sandbox Skill helpers | Helper/Skill names and return status, not bodies or script arguments |
| Child receipts | `src/fleet_rlm/engine/children.py` | Child IDs, copied inputs, promotion paths and digests |

Receipts cover the whole child tree and accompany root outputs and persisted completion events.

## Gold expectations

Reviewed expectations live in `StructuredExpectations` (`src/fleet_rlm/optimize/evidence.py`),
schema version 1:

- `artifacts`: declared paths under `artifacts/` with kind `text`, `json`, `csv`, or `python`, an
  expected value, optional key columns and tolerance, and for Python a bounded execution check
  (`execute`, `timeout_seconds`, `exit_code`, `stdout`).
- `children`: one entry per required successful child, listing normalized input paths and promoted
  artifact paths.

Gold is validated against the schema and never passed into the program. Only the scorer compares
observations with expectations.

## Why evidence is host-collected

- Execution receipts are collected before sandbox disposal.
- Declared Python artifact verification runs only in Daytona, once; a transport failure reports an
  unknown outcome and maintenance retries do not replay artifacts.
- Missing evidence fails closed: scorers raise `ScorerEvidenceError` instead of guessing.
- Missing usage remains unknown and earns no efficiency credit.

## Size bounds

Evidence is bounded: `MAX_EVIDENCE_BYTES = 256_000`, `MAX_ARTIFACT_BYTES = 64_000`, and
`MAX_ARTIFACTS = 32` in `src/fleet_rlm/optimize/evidence.py`. Bounds prevent a large artifact from
silently dominating a score.

## Related

- [Sessions and turns](primitives--session-and-turn)
- [Workspace dataset](primitives--workspace-dataset)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Artifacts and approval](systems--optimization--artifacts-and-approval)
