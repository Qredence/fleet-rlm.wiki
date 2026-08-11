# Routing evaluation
Active contributors: Zachary BENSALEM

Routing evaluation checks whether the RLM used the smallest suitable
capability. It scores owned public evidence rather than private prompts or
chain-of-thought and is not part of the normal product Turn request path.

## Curated route classes

| Class | Expected evidence | Intended use |
| --- | --- | --- |
| `python_native` | No semantic or recursive Tool call | Deterministic search, parsing, arithmetic, verification |
| `semantic_single` | One `llm_query` | One bounded semantic judgment |
| `semantic_batched` | `llm_query_batched` | Two or more independent judgments |
| `recursive_child` | `rlm_query`, native child depth, or child Sandbox | Iterative self-contained subproblem |
| `recursive_depth_fallback` | Depth-fallback termination | Child attempted another delegation; plain Sub LM answers and no grandchild is created |

The decision tree is explicit: Python first, then one semantic query, then a
batch for independent judgments, then recursion only when iterative isolation
is warranted. The curated matrix covers one scenario per class, including
exact arithmetic, semantic judgment, independent labels, sum-of-squares
delegation, and bounded recursive fallback.

## Scoring contract

`RoutingFacts` contains Tool counts, maximum child depth, fallback count,
child iterations, delegated prompt size, latency, Sandbox count, and total
Tool calls. `classify_routing_facts()` maps facts to one route. A
`RoutingScore` separately records:

- normalized answer correctness;
- the SHA-256 of the answer, not its body;
- whether observed and expected routes match; and
- `routing_efficiency` (`1.0` for a route match, otherwise `0.0`).

This separation makes an expensive but correct answer visible as a routing
regression. `summarize_scores()` reports route order, answer and route counts,
efficiency, latency, recursion bounds, and the decision tree without retaining
prompt bodies.

## Execution modes

**Deterministic validation** uses DummyLMs and in-process interpreters. The
same `run_routing_scenario()` harness can receive provider-backed caller-owned
models/interpreters for an explicit comparison, but it does not touch Session
or Turn persistence.

**Opt-in live matrix** is
`scripts/benchmarks/run_routing_eval.py`.
Dry mode writes a credential-free plan. `--live` requires the selected policy's
live switch, recursion when recursive scenarios are selected, and provider
credentials; it creates a temporary SQLite database and unique Daytona Volume,
runs each scenario up to eight repeats, reduces public SSE chunks, writes
answer hashes and aggregate facts, validates classifier consistency, and then
removes the temporary resources.

```bash
uv run python scripts/benchmarks/run_routing_eval.py \
  --output .scratch/routing-plan.json
uv run python scripts/benchmarks/run_routing_eval.py --live --repeat 3 \
  --timeout-seconds 1800 --output .scratch/routing-live.json
```

## Source map

| Concern | Full path |
| --- | --- |
| Scenarios, facts, classifier, scoring | `src/fleet_rlm/rlm/routing_eval.py` |
| Public SSE reducer and receipt validator | `scripts/benchmarks/run_routing_eval.py` |
| Classifier/scoring tests | `tests/unit/backend/rlm/test_routing_eval.py` |
| Receipt/CLI tests | `tests/unit/scripts/test_run_routing_eval.py` |

See [optimization system](systems--optimization),
[native RLM runtime](systems--rlm-runtime), and
[live verification](features--live-verification).
