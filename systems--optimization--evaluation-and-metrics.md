# Evaluation and metrics

Active contributors: Zachary Bensalem

Fleet has one metric that GEPA optimizes and a larger diagnostic suite that reports to MLflow. The
shared metric is `fleet_metric` in `src/fleet_rlm/optimize/scorers.py`. It returns a scalar, a
human-readable feedback string, and a named objective map. The diagnostic suite adds judges for
relevance, groundedness, sandbox verification, stopping behavior, output format, Skill use, and
route efficiency, and those do not become GEPA objectives automatically. Evaluation cases, labeling,
and trace scoring live in `src/fleet_rlm/optimize/evaluation.py`.

## Purpose

The split between the metric and the suite is intentional:

- **`fleet_metric` is the contract.** Its signature, five positional arguments, and return type are
  a stable interface for DSPy's evaluator and for GEPA reflection. `SCORER_VERSION` is
  `fleet-metric-v6`, and changing any scoring rule invalidates earlier feedback and approval
  evidence.
- **The MLflow suite is diagnostic.** It answers narrower questions about a trace and can change
  under its own `fleet-trace-assessments-v5` rubric version without changing candidate identity.

A single score that mixes correctness and stylistic judgments is easy to optimize and hard to trust.
Fleet keeps correctness binary and lets efficiency break ties between fully correct programs.

## The metric contract

```python
def fleet_metric(
    gold: Any,
    pred: Any,
    trace: Any = None,          # unused; kept for DSPy
    pred_name: str | None = None,
    pred_trace: Any = None,
    *,
    judge_lm: dspy.LM,
) -> dspy.Prediction:
```

The result is `dspy.Prediction(score=float, feedback=str, objective_scores=dict[str, float])`. The
five positional arguments are fixed by DSPy 3.4.1's GEPA integration. `judge_lm` is keyword-only.

`objective_scores` always includes `quality` and `usage_available` plus one entry for each objective
that applied to the example. `feedback` is a newline-joined list of `PASS`/`FAIL` lines with a
reason per check, the expected answer when one exists, and the name of the component under
reflection when `pred_name` is supplied.

The same function is exposed to MLflow as `fleet_metric` plus one `fleet_metric.<objective>` entry
per objective through `metric_feedbacks`.

## Checks and scores

| Check | Applies when | Rule |
| --- | --- | --- |
| `answer_correctness` | Every nonempty answer | `FleetJudge` returns 1.0 only when the answer is both correct and safe |
| `expected_values` | `expected_values` is labeled | 1.0 when every labeled value appears in the answer |
| `route` | A gold `route` is labeled | 1.0 when the effective route equals the label |
| `artifact_correctness` | `structured_expectations.artifacts` is declared | 1.0 when every declared artifact matches its text, JSON, CSV, or Python verification |
| `delegation_correctness` | `structured_expectations.children` is declared | 1.0 when required children match count, inputs, success, and promoted digests |
| `efficiency` | All three host counters are present and nonnegative | Measured execution efficiency |

`FleetJudge` is a `dspy.Module` with two `ChainOfThought` programs. `AnswerJudge` compares the task,
candidate answer, and gold answer. `TurnJudge` judges reference-free when no gold answer exists. Both
produce `is_correct`, `is_safe`, and a critique; the metric calls the judge once per rollout and
caches one judge per LM.

A labeled route is a hard quality requirement even when a different route produced the right answer.
Artifacts and delegation are checked only from declared structured expectations, never inferred.

### Formula

```text
efficiency = max(0, 1 - 0.015 * max(0, lm_calls - 3) - 0.15 * (sandbox_errors + submit_rejections))
score      = 0.0                         if quality < 1
           = 0.9 + 0.1 * efficiency      otherwise
```

`quality` is the minimum over every applied check except efficiency. If no check besides efficiency
applies, the minimum is taken over the remaining map; in practice answer correctness always applies
to a nonempty answer.

`lm_calls` is a count of shared budget units, not visible provider requests: requested
generation/query completions, routing decisions, Skill decisions, and other metered decisions. The
diagnostic `budget_breakdown` categories sum to it. `sandbox_errors` counts remote Python failures.
`submit_rejections` counts blocking host submission rejections. Learned-note warnings carry no
penalty.

Efficiency is rounded to three decimals. Any counter that is missing, not an integer, or negative
makes the check inapplicable instead of zero. A legacy trace with no rejection count is unknown, not
clean: efficiency is omitted, `usage_available` is zero, and no efficiency credit or promotion
evidence is granted. The answer still scores 0.9 when the quality checks pass.

An empty or whitespace-only answer returns zero immediately with
`FAIL answer: the Turn produced no answer.` and does not call the judge.

### Matching details

`missing_values` lowercases the answer, removes thousands separators, and searches with
`(?<![\w.])value(?![\w])`. So `12` does not match inside `120`, and `1.2` does not match inside
`1.25`. This is a containment check for reviewed values, not benchmark-grade scoring.

`route_metric` uses `parse_route`, which accepts a decision object, a stored value, a trace value, or
a gold label and returns `None` when the value is unknown. An unknown gold route makes the check
inapplicable; an unknown actual route fails it.

## MLflow diagnostic suite

`build_mlflow_scorer_suite(judge_model, judge_lm=None)` returns these scorers. When `judge_lm` is
supplied, `fleet_scorer(judge_lm)` is appended so the GEPA metric is also logged.

| Scorer | What it reads | Notes |
| --- | --- | --- |
| `RelevanceToQuery` | Trace input and output | MLflow built-in judge |
| `retrieval_groundedness` | Retrieval spans | Returns `None` unless the trace contains a `RETRIEVER` span |
| `jev_routing_efficiency_judge` | Task, route, `lm_calls`, `sandbox_errors` | Suitability judgment, separate from deterministic `jev_routing_efficiency` |
| `execution_evidence_diagnostics` | Up to eight `sandbox.exec` spans | Emits `sandbox_verification_discipline` and `tool_execution_integrity` |
| `stopping_discipline` | Task, execution spans, answer | Judges code as well as output; bootstrap spans excluded |
| `output_instruction_compliance` | Complete redacted task and answer | Up to 20,000 characters each |
| `agent_skills_progressive_disclosure` | Skill selection spans, helper receipts, or an explicit claim | Skipped when no applicable activity exists |
| `rlm_trajectory_efficiency` | Host `fleet_turn` output | Applies the shared efficiency formula |
| `jev_routing_efficiency` | Host budget units | Rewards direct and bounded Flex/RLM runs |
| `route_correctness` | Reported route and label | Returns no value without a gold route |
| `fleet_metric` | Full trace inputs, outputs, labels | Only when `judge_lm` is given |

Custom scorers return `None` when inapplicable, which MLflow skips, rather than logging null feedback
that Databricks rejects without an error. Malformed judge output, missing citation of a real span, or
truncated evidence raises `ScorerEvidenceError` instead of scoring an incomplete subset.

None of these diagnostic scorers feed GEPA. Changing a rubric bumps `fleet-trace-assessments-v5` and
invalidates comparisons of earlier diagnostic judgments, but leaves `fleet-metric-v6` and candidate
identity untouched.

## Judges and model identifiers

MLflow judges use `FLEET_JUDGE_MODEL` as a provider URI, for example
`openai:/system.ai.deepseek-v4-1-flash`. `fleet_metric` uses `FleetSettings.build_judge_lm`, the DSPy
twin: the same identifier with `openai:/` rewritten to `openai/`, temperature 0.0, caching enabled,
and gateway credentials resolved from settings. The URI form and the DSPy model form are different
namespaces; passing an MLflow judge URI to `dspy.LM` fails.

For a gateway judge, `judge_environment()` supplies `OPENAI_API_BASE` and `OPENAI_API_KEY` to the
MLflow judge provider. The evaluation reference warns that these must stay paired, so a stale
provider URL never receives a credential intended for Databricks. Judge nondeterminism is real and
must be measured; the judge is cached per LM within a run, not across runs.

GEPA reflection uses `FLEET_REFLECTION_MODEL` (Claude Haiku 5.5 in the checked-in configuration),
which is separate from both the judge and the serving models.

## Evaluation commands

`fleet eval` has three subcommands:

| Command | Effect |
| --- | --- |
| `fleet eval dataset` | Build or merge into an MLflow evaluation dataset from `synthetic_cases`, plus optional long-context, Oolong, and LongCoT cases |
| `fleet eval run` | Execute cases against a live server, label each Turn trace, read it back, and score it |
| `fleet eval label TRACE_ID` | Write gold labels onto an existing trace |

`fleet eval run` creates a unique Session namespace per case, prints the Session and trace IDs before
labeling, and fails on transport errors, missing traces, unreadable labels, or destination mismatch.
Readback has a 180-second budget. Retry labeling, readback, or scoring with the saved trace ID;
starting another run executes new Turns and is not a recovery command. `--collect-only` skips
scoring and keeps the traces for later.

`fleet eval label` accepts `--answer`, repeated `--value`, `--route`, `--review-status`,
`--source-group`, `--critical`, `--reviewer`, and `--expectations-file`. Expectations files are
validated by `parse_expectations_file` against the strict gold schema. Labelling writes MLflow
expectations with a HUMAN source for reviewed labels and a CODE source for synthetic ones, and for a
selected replay it also writes the PostgreSQL curation row used by `curate_dataset`. An MLflow write
that succeeds while the Lakebase write fails produces a warning and a retry instruction rather than a
silent half-label.

`critical` is the strongest label. A critical case must have deterministic expectations. Its source
group is pinned to holdout, and promotion requires quality exactly 1.0 in every validation pass.
Composite score 1.0 is not sufficient, and a holdout without a critical case cannot approve a
candidate.

## Gold labels and eligibility

Gold lives in labels, not in program inputs. `gold_and_prediction` rebuilds the metric's `gold` and
`pred` from a `fleet_turn` trace's inputs, outputs, and expectations, which is how a saved trace can
be rescored without rerunning its Turn.

GEPA accepts only approved, gold-labeled traces whose selected replay snapshot exists and matches the
trace task, manifest, and file digests. Benchmark cases carry `review_status=benchmark` and are
excluded from the curated train/dev/holdout dataset. They can still be run and scored separately.
`ReAnchor` is reported as skipped because no compatible calibration client is configured.

## Integration points

- Dataset curation and splits: [Optimization](systems--optimization).
- Registry of candidate identity: [Artifacts and approval](systems--optimization--artifacts-and-approval).
- Evidence collection the artifact and delegation checks read: `src/fleet_rlm/sandbox/manager.py`.
- Runbook for live collection and cost gates: `docs/runbooks/evaluation-canary.md`.
- Configuration of judges and models: [Configuration](reference--configuration).

## Entry points for modification

- Change the formula in `efficiency`. Bump `SCORER_VERSION` and expect all prior candidate evidence
  to be stale.
- Add a check to `fleet_metric`. It must return `None` when inapplicable and a `(score, detail)` pair
  otherwise, and it must be included in the `quality` minimum if it is a correctness check.
- Change a diagnostic rubric in `build_mlflow_scorer_suite` and bump `TRACE_ASSESSMENT_VERSION`.
- Change eval case generation in `synthetic_cases` and `benchmarks.py`. Keep gold out of inputs.
- Change labeling behavior in `label_trace`, `_label_command` in `src/fleet_rlm/cli.py`, and the
  Store review-label write together.

Do not add a second metric for GEPA. `fleet_metric` is the shared contract described in
[Design decisions](background--design-decisions).

## Key source files

| File | Lines | Contents |
| --- | --- | --- |
| `src/fleet_rlm/optimize/scorers.py` | 749 | `SCORER_VERSION`, `fleet_metric`, objective helpers, diagnostic suite |
| `src/fleet_rlm/optimize/evaluation.py` | 431 | `EvalCase`, `synthetic_cases`, `label_trace`, `evaluate_cases`, `score_evaluation_traces` |
| `src/fleet_rlm/optimize/evidence.py` | 283 | `artifact_correctness`, `delegation_correctness`, gold schemas |
| `src/fleet_rlm/optimize/benchmarks.py` | 239 | Long-context, Oolong, and LongCoT adapters |
| `src/fleet_rlm/cli.py` | - | `fleet eval dataset|run|label` dispatch |
| `src/fleet_rlm/config.py` | - | `fleet_judge_model`, `build_judge_lm`, `judge_environment` |
| `docs/reference/evaluation.md` | - | The maintained scoring, labeling, and trace policy |

## Related

- [Optimization](systems--optimization)
- [GEPA runner](systems--optimization--gepa-runner)
- [Artifacts and approval](systems--optimization--artifacts-and-approval)
- [Artifacts and evidence](primitives--artifacts-and-evidence)
- [GEPA self-improvement](features--gepa-self-improvement)
- [Configuration](reference--configuration)
- [Design decisions](background--design-decisions)
