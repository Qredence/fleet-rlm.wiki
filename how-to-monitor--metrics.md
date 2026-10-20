# Metrics

Active contributors: Zachary Bensalem

Fleet has no metrics subsystem. The numbers it does expose are host-recorded Turn
counters: shared LM budget units, sandbox error counts, submission rejections, and
a breakdown of where budget went. They are counted by the sandbox manager, read at
the end of a Turn, and copied into events, the stored Turn record, and trace
outputs. Nothing aggregates them over time.

## What is counted

| Counter | Unit | Source | Meaning |
| --- | --- | --- | --- |
| `lm_calls` | Budget units | `DaytonaSandboxManager.consume_budget` | Every metered model call in the Turn, including routed decisions |
| `budget_breakdown` | Budget units | Same | Split into `generation_query`, `routing`, `skill_selection`, and `other_decisions` |
| `sandbox_errors` | Count | `record_sandbox_error` | Remote Python executions that returned an error |
| `submit_rejections` | Count | `record_submit_rejection` | Blocking ungrounded SUBMIT rejections |
| Skill receipts | List | Sandbox runtime helpers | `helper`, `skill`, and `completed` per helper call in `skill_activity` |

Budget units are not tokens. `SandboxLM` charges one unit per call through the
manager. The root manager owns the counters and every child reads and writes the
same root, so `lm_calls` covers the whole agent tree for the Turn. `reset_turn_budget`
zeroes the counters and clears receipts at the start of each Turn. The Turn limit
is `max_llm_calls_per_turn`, default 150 in `config/fleet.toml`.

`budget_breakdown` categories are fixed at construction:
`generation_query`, `routing`, `skill_selection`, and `other_decisions`. Routing
and Skill selection are charged separately so the breakdown shows how much of the
budget went to deciding rather than generating. `other_decisions` is available for
in-sandbox decision calls that are charged without a more specific category.

`sandbox_errors` increments when the interpreter receives `response["error"]` from
remote Python. A lost transport is a different outcome and is marked as unknown,
not as a sandbox error. A timed out or cancelled execution has its own outcome
attribute. `submit_rejections` increments only when the grounding guard rejects a
SUBMIT, up to two per namespace. Rejections after the cap are accepted with the
`ungrounded_submit` attribute and are not counted here.

Skill receipts are emitted by `src/fleet_rlm/sandbox/runtime/repl.py`. Each
non-listing Skill helper call appends `{"helper", "skill", "completed"}`. The list
is bounded and a `skill_activity_truncated` flag marks overflow. Receipts record
that a helper ran, not the arguments or the result.

## Where the numbers appear

```mermaid
graph TD
    Manager["Sandbox manager counters"] --> BudgetEvent["SSE budget_update"]
    Manager --> Span["sandbox.exec and fleet_turn spans"]
    Manager --> Prediction["Prediction fields"]
    Prediction --> Complete["SSE turn_complete"]
    Prediction --> Store["Postgres Turn record"]
    Complete --> TUI["Terminal Turn card"]
```

- **`budget_update` events.** `consume_budget` emits the current counters with
  `max_llm_calls` after every charge. The event sets `tokens=None` and
  `estimated_cost=None`, because Fleet does not price calls in that path. The
  client updates its budget meter from this event.
- **`turn_complete` event.** Carries `lm_calls`, `sandbox_errors`,
  `submit_rejections`, and `budget_breakdown` alongside the answer, route, and
  trace ID. The Terminal Turn card and the session footer read these fields.
- **Persisted Turn record.** `commit_turn` stores the same four fields in the
  Turn JSON and repeats them in the stored completion result. Session history
  therefore retains per-Turn cost evidence even after the process restarts.
- **Trace attributes.** The `fleet_turn` root span outputs include the four
  counters. `sandbox.exec` spans carry `outcome`, `transport_retries`, and
  `host_calls`, and LM spans carry `mlflow.chat.tokenUsage` when the provider
  reported numeric usage.
- **Skill receipts.** They appear in the `sandbox.exec` span outputs as
  `skill_activity` and `skill_activity_truncated`, and in the `repl_output` SSE
  event. They are not added to the Turn record.

## Token usage

Token counts come from a separate path, not from the budget counters.
`src/fleet_rlm/lm_usage.py` installs a DSPy callback that opens a nested usage
tracker per generative call, normalizes the provider numbers, and annotates the
active LM span with `mlflow.chat.tokenUsage`. `_DecisionWorkerUsage` does the same
for TypeSafe decision calls, which are batched through native DSPy workers.

Missing usage stays unknown. `_usage_summary` keeps only finite non-negative
numbers and derives a total only when prompt and completion counts are both
present. `LMUsageCallback.finish_usage` never manufactures a missing total, and it
restores the parent tracker even when a call failed. On the evaluation side,
`efficiency_metric` returns `None` when any counter is missing or has the wrong
type, and `fleet_metric` then adds the line "Execution usage unavailable; no
efficiency credit or promotion evidence." A missing number is not treated as zero.

## How scoring uses the counters

`efficiency` in `src/fleet_rlm/optimize/scorers.py` is:

```text
max(0, 1 - 0.015 * max(0, lm_calls - 3) - 0.15 * (sandbox_errors + submit_rejections))
```

The first three budget units are free, each further unit costs 0.015, and each
remote error or blocking rejection costs 0.15. `fleet_metric` gives a correct
answer `0.9 + 0.1 * efficiency`, and an incorrect answer zero. Efficiency is a
quality objective, so wasted budget or repeated failures reduce the score without
changing the answer check.

The same counters feed MLflow scorers such as `rlm_trajectory_efficiency` and the
trace efficiency views. Those scorers report to MLflow but do not automatically
drive GEPA search. Only `fleet_metric` does. See
[Evaluation and metrics](systems--optimization--evaluation-and-metrics) for
the full scoring policy.

## What does not exist

There is no Prometheus scrape endpoint, no OpenTelemetry metric exporter, no
StatsD client, and no periodic aggregation job. Counters live in memory for the
duration of a Turn, then exist only as event payloads, stored Turn records, and
trace attributes. There is no alert when budget is exhausted or when sandbox
errors spike.

If a deployment needs dashboards or alerts, it must derive them outside Fleet,
for example by querying stored Turns or the MLflow trace tables. Build that on the
documented fields rather than adding a second in-process counter.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/sandbox/manager.py` | Counter ownership, budget categories, `budget_update` |
| `src/fleet_rlm/sandbox/interpreter.py` | Sandbox error and submit rejection recording |
| `src/fleet_rlm/sandbox/runtime/repl.py` | Skill invocation receipts |
| `src/fleet_rlm/lm_usage.py` | Token usage capture and span attributes |
| `src/fleet_rlm/engine/turn.py` | Counter collection and `turn_complete` payload |
| `src/fleet_rlm/store/db.py` | Persisted Turn record fields |
| `src/fleet_rlm/optimize/scorers.py` | Efficiency formula and `fleet_metric` |
| `src/fleet_rlm/api/events.py` | SSE envelope around counter events |
| `config/fleet.toml` | `max_llm_calls_per_turn` and Turn timeout |

## Related

- [Monitoring](how-to-monitor)
- [Logging](how-to-monitor--logging)
- [Tracing](how-to-monitor--tracing)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Observability and traces](features--observability-and-traces)
- [Deployment](deployment)
