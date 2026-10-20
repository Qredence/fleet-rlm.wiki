# GEPA self-improvement

Active contributors: Zachary Bensalem

GEPA is Fleet's native DSPy optimizer. It proposes changes to predictor instructions and to Flex
module source, scores candidates on curated replays, and installs a candidate only after paired
validation and an explicit approval step. Optimization is an operator action, not part of serving
and not an automatic CI or release step.

## Purpose

Fleet has two optimization targets with different shapes:

- Ordinary predictors carry instructions. GEPA can rewrite those instructions.
- Flex is a module whose Python source GEPA treats as one component. A candidate can replace its
  control flow and DSPy calls through DSPy's built-in code proposer. Predictors inside that Flex
  are owned by the source and are not tuned separately.

The point is to improve measured Turn quality under a fixed evaluation contract, not to let a
candidate grade its own work. Gold answers, expected values, and structured artifact or delegation
expectations stay outside model inputs. Scoring reads host-collected execution evidence.

## What is optimized

| Component | Kind | Notes |
| --- | --- | --- |
| `triage` (`TurnTriage`) | Instructions | Route choice |
| `direct_cot` (`DirectAnswer`) | Instructions | The no-code answer |
| `primary_rlm.generate_action` and `primary_rlm.extract` (`FleetTask`) | Instructions | The RLM action loop and final extraction |
| Flex module source | Python code | Whole-module source component |
| `skill_selector` (`SkillRelevance`) | Instructions | Tuned like any other predictor when present |

The optimizer runs `AdaptiveFleetEngine` end to end with the deployment's current settings,
including persisted Session overrides. The manifest records effective model configuration for
provenance; replay execution uses current credentials and configuration rather than captured ones.

## Data curation

```mermaid
stateDiagram-v2
    [*] --> Captured: selected Turns with replay capture
    Captured --> Labeled: fleet eval label
    Labeled --> Curated: approved, gold answers, source group
    Curated --> Search: train and dev only
    Search --> Candidate: GEPA proposals
    Candidate --> Validation: three paired passes on dev and holdout
    Validation --> Approval: gates pass
    Approval --> Installed: operator approves matching identities
    Installed --> [*]
    Validation --> Rejected: any gate fails
    Rejected --> [*]
```

A replay snapshot is required for GEPA eligibility. Capture is off by default; a selected Turn
stores an immutable snapshot in `fleet_lite_replay_snapshots` in the same transaction as successful
completion. The snapshot holds bounded workspace file bytes, conversation history, memory, the
dataset handle, the Skills catalog and revision, execution mode, non-secret configuration, timeout,
and Fleet version. Workspace input is limited to 8 MB.

GEPA accepts only approved, gold-labeled traces whose snapshot exists, passes integrity checks, and
matches the trace's task, manifest, and file digests. Unselected, missing, changed, or malformed
snapshots are excluded. The isolated rollout restores captured bytes and the Skills revision
instead of reading the mutable current workspace. Snapshots expire after 30 days and are pruned
when the Store initializes, along with their curation rows.

The curated dataset needs at least 8 approved examples from at least 3 source groups. Groups are
source lineages, and the split keeps a group's examples together so near-duplicates do not leak
between search and holdout.

### Why benchmark traces are excluded

Benchmark cases are labeled `review_status=benchmark`. They exist to measure the system on
external tasks and are run separately with `fleet eval run`. Using them for GEPA search or
validation would turn a benchmark into training data and make reported benchmark results
meaningless. They are therefore excluded from the curated train, dev, and holdout sets.

## Search and validation

Search uses train and dev data. Holdout is not touched until a candidate exists. Each candidate
and the incumbent then run three paired validation passes on dev and holdout.

Promotion requires all of the following:

- No aggregate quality regression on dev or holdout.
- Improved dev composite score.
- No holdout composite regression.
- Zero holdout execution errors.
- Measured usage evidence.
- Every critical holdout case at quality 1 in every pass.

Critical cases are labeled by a reviewer with `fleet eval label ... --critical` and one or more
value expectations. Their complete source groups are pinned to holdout. A composite score of 1 is
not the critical-case rule; the rule is per-case quality 1 on every pass. Approval fails closed
when the holdout has no critical case.

The shared metric is `fleet_metric`, with `SCORER_VERSION` `fleet-metric-v6`. It takes five
positional arguments and returns `dspy.Prediction(score, feedback, objective_scores)`. An empty
answer or any failed applicable quality check scores zero; otherwise the score is
`0.9 + 0.1 * efficiency`, where efficiency subtracts for budget units beyond three and for sandbox
errors plus submit rejections. Missing legacy counters leave efficiency unknown rather than zero.

## Artifacts and approval

Candidate programs and manifests are separate from the operator-approved active pointer. A
candidate file existing on disk is not installed.

Approval rechecks that the current incumbent, configuration, code, and dependency identities match
the candidate manifest. A mismatch requires reevaluation. There is no unchecked installation or
rollback path: an older manifest is not a safe revert, and installing it requires the same checks
as a forward candidate. An approved candidate is loaded at the next Turn start.

## Budget economics

`fleet optimize` accepts `--gepa-budget light|medium|heavy` or an explicit `--max-metric-calls`.
The metric-call budget bounds scoring calls, not total cost.

Other spending includes:

- Reflection model calls that propose candidates.
- Judge calls inside `fleet_metric`.
- Retries after parse or provider errors.
- Sandbox lifecycle for each isolated rollout.
- Three paired validation passes for every candidate and the incumbent.
- Final validation and artifact verification.

A metric-call cap is therefore a floor on work, not a ceiling on spend. Plan live optimization with
a separate spend cap and disposable resources.

## What a passing gate proves

A passing gate supports a narrow claim: under the recorded configuration, data, and metric
version, the candidate met the documented promotion conditions on the curated dev and holdout
sets.

It does not prove:

- That answer quality improves on unseen tasks or real traffic.
- That benchmark results improve, since benchmark traces are excluded.
- That latency, token usage, or provider behavior improve; those are diagnostics, not weighted
  objectives.
- That delegation or artifact behavior is correct merely because the final answer is correct.
  Those checks need execution receipts and structured expectations.
- That a live provider or Daytona deployment will behave the same way offline tests did.

Passing unit tests and offline contract tests is separate evidence from a measured workload gain.
Report measured results separately from intended behavior and unverified claims.

## Entry points for modification

- Change metrics, objectives, or gates in `src/fleet_rlm/optimize/scorers.py` and
  `src/fleet_rlm/optimize/gepa.py`; metric changes invalidate incompatible evidence.
- Change dataset curation in `src/fleet_rlm/optimize/dataset.py`.
- Change candidate identity or approval checks in `src/fleet_rlm/optimize/artifacts.py`.
- Change replay capture or review in `src/fleet_rlm/replay.py` and `src/fleet_rlm/optimize/evaluation.py`.
- Change the CLI surface in `src/fleet_rlm/cli.py` and `/optimize` in `src/fleet_rlm/tui/commands.py`.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/optimize/gepa.py` | GEPA runner, paired validation, promotion gates |
| `src/fleet_rlm/optimize/scorers.py` | `fleet_metric`, objective scorers, scorer version |
| `src/fleet_rlm/optimize/dataset.py` | Curated dataset loading and source groups |
| `src/fleet_rlm/optimize/artifacts.py` | Candidate artifacts, manifests, compiled program loader |
| `src/fleet_rlm/optimize/evidence.py` | Host-collected artifact and delegation evidence |
| `src/fleet_rlm/optimize/evaluation.py` | Labels, replay eligibility, scoring entry points |
| `src/fleet_rlm/replay.py` | Immutable snapshot capture and review |
| `docs/reference/evaluation.md` | Current scoring and promotion policy |
| `tests/optimize/test_native_gepa.py` | Native compilation with scripted models and a fake interpreter |
| `docs/runbooks/evaluation-canary.md` | Live canary procedure |

## Related

- [Optimization subsystem](systems--optimization)
- [GEPA runner](systems--optimization--gepa-runner)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Artifacts and approval](systems--optimization--artifacts-and-approval)
- [Observability and traces](features--observability-and-traces)
- [Hybrid routing](features--hybrid-routing)
- [Child delegation](features--child-delegation)
- [Glossary](overview--glossary)
