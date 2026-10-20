# Optimization

Active contributors: Zachary Bensalem

The optimization subsystem turns reviewed Turns into a GEPA-compiled program for one Session. It
owns dataset curation, scoring, the GEPA runner, execution evidence, Pydantic gold schemas, and
candidate artifacts with their approval gate. It does not own serving: the engine loads whatever
compiled file the Session's path points to, and the optimizer only writes that file when an operator
approves a candidate.

## Purpose

Fleet's optimization story has one rule that shapes the rest of the subsystem: candidate self-reports
are never trusted. Gold answers stay out of program inputs, execution evidence is collected by the
host from the sandbox before disposal, and promotion is recomputed from stored per-example scores
rather than from a saved verdict. Everything in `src/fleet_rlm/optimize/` supports that rule.

The subsystem answers four questions:

1. Which Turns are eligible to be search data, and how are they grouped so correlated work does not
   cross partitions?
2. What scalar score does one candidate Turn receive, and what feedback does the reflection model see?
3. What did the candidate actually do in the sandbox, measured independently of what it claimed?
4. May this candidate replace the incumbent, and under what recorded identities?

The user-facing narrative is [GEPA self-improvement](features--gepa-self-improvement). This
page is the map of the code.

## Directory layout

```text
src/fleet_rlm/optimize/
├── __init__.py       package marker
├── dataset.py        curated examples, source-group split, Postgres and MLflow loaders
├── scorers.py        fleet_metric, objective helpers, MLflow diagnostic suite
├── evidence.py       gold schemas, artifact and delegation checks, host evidence collection
├── artifacts.py      isolated rollout wrapper, promotion gate, manifest, approval, loader
├── gepa.py           fleet optimize: baseline, compile, paired validation, report, approval entry
├── evaluation.py     eval cases, SSE runner, labelling, trace readback, scoring
└── benchmarks.py     synthetic long-context and public benchmark adapters (never GEPA training data)
```

Tests for this subsystem are in `tests/optimize/`: `test_optimization.py` covers the runner and gate,
`test_scorers.py` the metric and MLflow suite, `test_evidence.py` the gold schemas, `test_artifacts.py`
the gate and loader, `test_evaluation.py` collection and scoring, `test_native_gepa.py` real DSPy
compilation with scripted models, and `test_benchmarks.py` the adapters.

## Key abstractions

| Abstraction | Code | Role |
| --- | --- | --- |
| `curate_dataset` | `src/fleet_rlm/optimize/dataset.py` | Loads approved examples, deduplicates by replay identity, refuses small datasets |
| `grouped_split` | `src/fleet_rlm/optimize/dataset.py` | Splits by source lineage; critical groups pin to holdout |
| `fleet_metric` | `src/fleet_rlm/optimize/scorers.py` | The one GEPA/evaluation metric, returning `dspy.Prediction(score, feedback, objective_scores)` |
| `build_mlflow_scorer_suite` | `src/fleet_rlm/optimize/scorers.py` | Diagnostic MLflow judges plus optional `fleet_metric` scorer |
| `StructuredExpectations` | `src/fleet_rlm/optimize/evidence.py` | Validated artifact and child gold, bounded and strict |
| `collect_artifacts` | `src/fleet_rlm/optimize/evidence.py` | Host-side collection of `artifacts/` bytes and digests |
| `artifact_correctness`, `delegation_correctness` | `src/fleet_rlm/optimize/evidence.py` | Pure comparisons over collected evidence |
| `IsolatedFleetProgram` | `src/fleet_rlm/optimize/artifacts.py` | Gives every rollout a fresh engine and always shuts it down |
| `promotion_gate` | `src/fleet_rlm/optimize/artifacts.py` | Recomputes the gate from three paired passes |
| `ArtifactManifest` | `src/fleet_rlm/optimize/artifacts.py` | Digest, lineage, evaluation, verdict, dependency identities |
| `approve_candidate` | `src/fleet_rlm/optimize/artifacts.py` | Rechecks gate, bytes, and identities, then atomically installs |
| `CompiledProgramFile` | `src/fleet_rlm/optimize/artifacts.py` | Loads and hot-reloads the active compiled program |
| `EvalCase` | `src/fleet_rlm/optimize/evaluation.py` | One labeled evaluation case with review status and source group |

## Flow

```mermaid
graph TD
    A[Turn runs with replay capture selected] --> B[Immutable snapshot in fleet_lite_replay_snapshots]
    B --> C[fleet eval label: review status, source group, gold, route, critical]
    C --> D[fleet_lite_review_labels curation row]
    D --> E[curate_dataset: Postgres first, then MLflow; dedupe by replay identity]
    E --> F{at least 8 examples from 3 groups?}
    F -->|no| G[Refuse with a clear message]
    F -->|yes| H[grouped_split by source lineage]
    H --> I[train and dev used for GEPA search]
    I --> J[Selected candidate program]
    J --> K[Three paired validation passes on dev and holdout]
    K --> L[promotion_gate recomputed from stored passes]
    L --> M{PASS?}
    M -->|no| N[Candidate saved with manifest, not approvable]
    M -->|yes| O[fleet optimize --approve VERSION]
    O --> P[approve_candidate rechecks gate, digest, incumbent, config, code, dependencies]
    P --> Q[Atomic write to .fleet/compiled/<session>.json]
    Q --> R[Engine reloads at next Turn start]
```

Search and validation are separate phases. Holdout is not visible to `dspy.GEPA`; it is scored only
after the candidate has been selected, and the same three passes establish baseline and candidate
behavior under identical settings.

## Boundaries with other subsystems

- **Engine.** GEPA tunes the `AdaptiveFleetEngine` predictors and Flex source. The engine also calls
  `fleet_metric` only indirectly, through the evaluator. See [Engine](systems--engine) and
  [Routing and programs](systems--engine--routing-and-programs).
- **Replay.** Eligibility requires an immutable selected snapshot; the optimizer never reconstructs
  a missing workspace. See [Session and workspace](systems--session-and-workspace).
- **Store.** Curation labels live in PostgreSQL, and snapshots are pruned with them by the Store.
- **Observability.** GEPA compiles and evaluations log to MLflow; trace identity and readback rules
  live in `src/fleet_rlm/observability.py` and the evaluation reference.

## Entry points for modification

| Change | File | Caution |
| --- | --- | --- |
| Scoring formula or checks | `src/fleet_rlm/optimize/scorers.py` | Bump `SCORER_VERSION`; old evidence becomes stale |
| Dataset eligibility or split policy | `src/fleet_rlm/optimize/dataset.py` | Keep source-group grouping and benchmark exclusion |
| Promotion policy | `src/fleet_rlm/optimize/artifacts.py` | Bump `APPROVAL_POLICY_VERSION`; the gate validates it |
| Search loop or budgets | `src/fleet_rlm/optimize/gepa.py` | Use native DSPy GEPA; do not add a custom search loop |
| Gold schema | `src/fleet_rlm/optimize/evidence.py` | Strict models; extra fields are rejected |
| Diagnostic scorers | `src/fleet_rlm/optimize/scorers.py` | They do not feed GEPA unless the metric changes |
| Eval cases or labelling | `src/fleet_rlm/optimize/evaluation.py` | Preserve idempotency and readback error handling |

## Key source files

| File | Lines | Contents |
| --- | --- | --- |
| `src/fleet_rlm/optimize/gepa.py` | 511 | `fleet optimize` flow, isolated factory, validation, report |
| `src/fleet_rlm/optimize/scorers.py` | 749 | `fleet_metric`, objectives, MLflow diagnostic suite |
| `src/fleet_rlm/optimize/evaluation.py` | 431 | Eval cases, runner, labelling, readback, scoring |
| `src/fleet_rlm/optimize/evidence.py` | 283 | Gold schemas and host evidence checks |
| `src/fleet_rlm/optimize/dataset.py` | 233 | Curation and source-group splitting |
| `src/fleet_rlm/optimize/artifacts.py` | 232 | Rollout wrapper, gate, manifest, approval, loader |
| `src/fleet_rlm/optimize/benchmarks.py` | 239 | Long-context and public benchmark adapters |
| `docs/reference/evaluation.md` | - | The maintained scoring and promotion policy |

## Related

- [GEPA runner](systems--optimization--gepa-runner)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Artifacts and approval](systems--optimization--artifacts-and-approval)
- [GEPA self-improvement](features--gepa-self-improvement)
- [Artifacts and evidence](primitives--artifacts-and-evidence)
- [Design decisions](background--design-decisions)
- [Engine](systems--engine)
