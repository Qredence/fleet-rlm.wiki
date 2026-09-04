# Routing evaluation
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Routing evaluation measures whether a Turn chose the cheapest adequate
execution route, separately from whether its answer was correct. The current
route classes are native Python, one Sub-LM judgment, batched Sub-LM judgments,
one recursive child, a recursive batch, and the fixed-depth fallback.

## How it works

`src/fleet_rlm/optimization/routing.py` defines curated scenarios, owned
observable `RoutingFacts`, route classification, and `RoutingScore`. Facts come
from tool observations, recursive summaries, child depth/iteration counts,
latency, sandbox counts, and peak child concurrency. Prompts and chain of
thought are not used as evaluation evidence.

`answer_correct` and `routing_match` are independent fields. A correct answer
can still be a routing miss when it used a child RLM for deterministic
arithmetic. `routing_efficiency` summarizes the route choice after the two
dimensions are retained separately.

```mermaid
graph TD
    Scenario["CURATED_ROUTING_SCENARIOS"] --> Harness["run_routing_scenario"]
    Harness --> Details["public execution details"]
    Harness --> Summary["RecursiveCallSummary"]
    Details --> Facts["RoutingFacts"]
    Summary --> Facts
    Facts --> Classify["classify_routing_facts"]
    Classify --> Score["RoutingScore"]
```

The decision ladder is: Python for deterministic work; `llm_query` for one
bounded semantic judgment; `llm_query_batched` for independent judgments;
`rlm_query` for one iterative subproblem; `rlm_query_batched` for independent
iterative subproblems; and the bounded Sub-LM fallback beyond the native child
depth.

## Benchmark hooks

The executable benchmark entry point is
`scripts/benchmarks/run_routing_eval.py`. Supporting benchmark/evaluation
modules include `scripts/benchmarks/rlm_eval_dataset.py`,
`run_rlm_latency.py`, `corpus_chain.py`, `judges.py`, `align_judges.py`, and
`scorers.py`.

The Makefile's current live benchmark targets are
`make benchmark-daytona-lifecycle` and
`make benchmark-native-long-context`. Routing evaluation itself is an explicit
operator or test action; the ordinary check lane does not infer credentials.

## Integration points

- [Optimization](systems--optimization) can consume routing evidence.
- [Recursive calls](systems--rlm-runtime--recursive-calls) define the
  measured delegation ladder.
- [Observability](systems--observability) describes aggregate trace use.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/optimization/routing.py` | Scenarios, facts, classification, and scoring |
| `src/fleet_rlm/rlm/recursion.py` | Delegation metrics and summaries |
| `scripts/benchmarks/run_routing_eval.py` | Routing harness entry point |
| `scripts/benchmarks/rlm_eval_dataset.py` | Evaluation dataset helpers |
