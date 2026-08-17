# Routing evaluation

Active contributors: Zachary BENSALEM

## Purpose

A Fleet Turn can answer a question through several routes: plain Python in the
REPL, a single sub-LM judgment (`llm_query`), a batched sub-LM call, a
recursive child RLM (`rlm_query`), a bounded batch of children, or the
depth-fallback sub-LM. Routing evaluation measures two things separately: whether
the answer is correct, and whether the model picked the cheapest adequate
route. Cheap routes are preferred; using a child sandbox for arithmetic is a
routing miss even when the answer is right.

## How it works

`src/fleet_rlm/rlm/routing_eval.py` measures routing only from owned public
facts: tool observations, recursive summaries, sandbox creation counts,
latency, and the final answer. It never reads model prompts or chain-of-thought.

- `CURATED_ROUTING_SCENARIOS` defines one benchmark case per route class, each
  with an `expected_route` and an expected answer.
- `RoutingFacts` aggregates observable evidence (tool counts, child depth,
  child iterations, prompt chars, sandbox count, latency, peak child
  concurrency). `facts_from_execution_details` projects public tool
  observations; `facts_from_recursive_summary` projects the Run-owned
  `RecursiveCallSummary`.
- `classify_routing_facts` maps facts onto one `RoutingClass`
  (`python_native`, `semantic_single`, `semantic_batched`, `recursive_child`,
  `recursive_batch`, `recursive_depth_fallback`).
- `RoutingScore` keeps `answer_correct` and `routing_match` (plus a binary
  `routing_efficiency`) as independent columns. `score_routing_execution` and
  `summarize_scores` produce summaries without retaining prompts or bodies.
- `run_routing_scenario` executes a scenario in an isolated harness using
  caller-owned interpreters and LMs: deterministic tests use fakes, and the
  live lane injects provider-backed ones. No Session or Turn persistence is
  touched.

Complementing that, `src/fleet_rlm/rlm/delegation_metrics.py` accumulates
content-free, thread-safe counters per Run: LM call counts/latency/tokens by
role and recursive depth, child starts/completions, peak child concurrency,
and depth-fallback calls. `DelegationMetricsSnapshot.as_dict()` is the
JSON/MLflow-safe form consumed by spans and the GEPA lane.

## Feeding optimization

Routing scores and delegation snapshots are the offline GEPA lane's objective
evidence: they tell the optimizer whether instructions or signatures caused
the same answers with cheaper routes, without needing provider transcripts.
See [Optimization](systems--optimization) for the lane itself, and
`docs/how-to-guides/evaluation-optimization.md` for the workflow.

## Benchmark hooks

Under `scripts/benchmarks/`:

- `scripts/benchmarks/run_routing_eval.py` — the routing harness entry point.
- `scripts/benchmarks/run_prime_oolong.py` — the pinned Prime Oolong
  long-turn benchmark, driven by `make benchmark-oolong`
  (`legacy-report` JSON under `.scratch/benchmark-reports/`).
- `scripts/benchmarks/run_native_long_context.py` — native whole-value URL
  context measurement at 1/5/10 MiB, driven by
  `make benchmark-native-long-context`.
- Supporting lanes: `rlm_eval_dataset.py`, `run_rlm_latency.py`, `corpus_chain.py`,
  `judges.py`/`align_judges.py`, `annotate_traces.py`.

Both Makefile lanes write reports under the local-only `.scratch/` tree and
require an explicitly credentialed profile; the default `make check` suite
masks them out.

## Key source files

| Path | Role |
|------|------|
| `src/fleet_rlm/rlm/routing_eval.py` | Scenarios, routing facts, classification, scoring, isolated harness runner |
| `src/fleet_rlm/rlm/delegation_metrics.py` | Thread-safe per-Run LM/delegation counters, MLflow-safe snapshot |
| `src/fleet_rlm/rlm/recursive_calls.py` | Emits the recursive summaries and traces the metrics consume |
| `scripts/benchmarks/run_routing_eval.py` | CLI entry for routing evaluation |
| `scripts/benchmarks/run_prime_oolong.py` | Prime Oolong long-turn benchmark |
| `scripts/benchmarks/run_native_long_context.py` | Native long-context benchmark |

## Related pages

- [Optimization](systems--optimization) — GEPA lane consuming this
  evidence.
- [Recursive turns](features--recursive-turns) — the delegation ladder being
  measured.
