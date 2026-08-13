# Routing evaluation
Active contributors: Zachary BENSALEM


Routing evaluation measures whether the Root model picks the right tool on the delegation ladder: Python for deterministic work, a Sub-LM for a semantic judgment, or a native child RLM for an iterative subproblem. It scores this from public execution evidence only, never from private model prompts or chain-of-thought, and it does so as an isolated benchmark that leaves no persisted state.

## Purpose

The routing benchmarks exist to answer two questions separately: did the model produce the correct answer, and did it use the cheapest appropriate route to get there? A correct answer reached by needlessly spawning child RLMs is a routing miss. The evaluator records both answer correctness and a routing-efficiency score, plus bounded facts such as tool counts, sandbox count, latency, recursion depth, and peak child concurrency.

## The delegation ladder measured

The evaluator classifies each run into one of six routes, in this order:

1. `python_native`: deterministic work done in the REPL.
2. `semantic_single`: one `llm_query` Sub-LM judgment.
3. `semantic_batched`: independent `llm_query_batched` judgments.
4. `recursive_child`: one native child RLM via `rlm_query`.
5. `recursive_batch`: ordered native children via Root-only `rlm_query_batched`.
6. `recursive_depth_fallback`: a child request beyond one native level, resolved by the Sub-LM fallback without a new Sandbox.

The full decision tree is documented as a constant in `src/fleet_rlm/rlm/routing_eval.py` and surfaced through `routing_decision_tree()`. It mirrors the delegation ladder described in [Recursive turns](features--recursive-turns).

```mermaid
flowchart TD
    RUN[run a curated scenario] --> FACTS[collect RoutingFacts from public events]
    FACTS --> CLS{classify_routing_facts}
    CLS -->|depth_fallback>0| FB[recursive_depth_fallback]
    CLS -->|rlm_query_batched used| RB[recursive_batch]
    CLS -->|rlm_query used| RC[recursive_child]
    CLS -->|llm_query_batched used| SB[semantic_batched]
    CLS -->|llm_query used| SS[semantic_single]
    CLS -->|none| PY[python_native]
    FB --> SCORE[score_routing_execution: answer + efficiency]
    RB --> SCORE
    RC --> SCORE
    SB --> SCORE
    SS --> SCORE
    PY --> SCORE
    SCORE --> SUM[summarize_scores -> bounded receipt]
```

## How it works

`CURATED_ROUTING_SCENARIOS` in `src/fleet_rlm/rlm/routing_eval.py` defines six owned cases with an expected route and expected answer but no hidden model text expectations, for example `python-exact-deterministic` (expects `python_native`), `semantic-single-judgment`, `semantic-independent-batch`, `recursive-iterative-subproblem`, `recursive-independent-batch`, and `recursive-depth-fallback`.

`RoutingFacts` aggregates observable facts: `tool_counts`, `native_child_count`, `max_native_child_depth`, `depth_fallback_count`, `child_iterations`, `recursive_prompt_chars`, `latency_ms`, `sandbox_count`, `total_tool_calls`, `recursive_batch_calls`, and `peak_child_concurrency`. These are derived from Tool observations and the recursive summary, never from CoT or private messages. `classify_routing_facts` maps the facts to the observed route.

`score_routing_execution` keeps answer correctness and routing efficiency separate. It computes an answer SHA-256, checks fragments or exact text, and sets `routing_efficiency` to 1.0 only when the observed route matches the expected route. `summarize_scores` returns a repeatable summary with match counts, efficiency, latency, recursion, and sandbox maxima plus the decision tree.

## The benchmark script

`scripts/benchmarks/run_routing_eval.py` is a benchmark entry point. Default mode is a credential-free plan/validator that writes the expected route matrix without calling a provider. With `--live` it boots one isolated Fleet app with a temporary SQLite database and a unique Daytona Volume, runs the curated routes as real Turns, and writes a bounded receipt (`schema: fleet.routing-eval-live/v1`). Live mode requires the selected profile to enable recursion (`recursion_enabled=true`), reads evidence only from public SSE chunks, and `validate_receipt` fails closed if the classifier facts drift from the observed routes. The receipt records `privacy` flags asserting that no prompt bodies or private model messages are retained.

## Benchmark profiles

`config/fleet.toml` defines the `daytona-bench` and `daytona-bench-40` profiles for this work. Both point the Root and Sub models at the Databricks AI Gateway with 8,000-token roles, keep cache disabled, and set MLflow tracing off so benchmarks stay traceless. `daytona-bench` sets `rlm.verbose = false` to keep host logs free of model execution output, and `daytona-bench-40` raises `rlm.max_iterations` to 40. The benchmark optional dependency set is `benchmark` in `pyproject.toml`, which pulls in `databricks-agents`.

Delegation measurements are produced by `src/fleet_rlm/rlm/delegation_metrics.py`, a thread-safe accumulator that records Root and Sub LM calls at depth 0 and depth 1, recursive child and batch counts, children started and completed, peak concurrency, depth fallbacks, and per-role latency and token totals. Its snapshot is JSON and MLflow-safe and contains no prompt or body content.

## Integration points

- The evaluator reuses the same `RecursiveRLMExecutor`, native RLM builder, and interpreter contracts as product execution, so live evidence reflects real behavior.
- The deeper methodology is documented in `docs/how-to-guides/evaluation-optimization.md`.
- The `benchmark` extras and the benchmark profiles gate which dependencies and policy the lane uses.

## Entry points for modification

- Add or edit scenarios and the decision tree in `src/fleet_rlm/rlm/routing_eval.py`.
- Change scoring or aggregation in `score_routing_execution` and `summarize_scores`.
- Adjust the live runner and receipt validator in `scripts/benchmarks/run_routing_eval.py`.
- Change benchmark model or budget policy in the `daytona-bench` and `daytona-bench-40` profiles of `config/fleet.toml`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/routing_eval.py` | Scenarios, decision tree, fact classification, scoring. |
| `src/fleet_rlm/rlm/delegation_metrics.py` | Thread-safe delegation measurements. |
| `scripts/benchmarks/run_routing_eval.py` | Routing matrix runner and live receipt validator. |
| `config/fleet.toml` | `daytona-bench` and `daytona-bench-40` profiles. |
| `docs/how-to-guides/evaluation-optimization.md` | Methodology and interpretation guide. |
| `pyproject.toml` | `benchmark` optional dependencies (`databricks-agents`). |

See [Recursive turns](features--recursive-turns) for the ladder being measured, and [Profiles and policy](features--profiles-and-policy) for how the benchmark profiles resolve models and credentials. Benchmark and validation tooling is grouped under [Benchmarks and scripts](how-to-contribute--tooling).
