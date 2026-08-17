# Recursive turns

Active contributors: Zachary BENSALEM, Zochory

## Purpose

A normal Fleet Turn runs one DSPy `dspy.RLM` in one Daytona sandbox: the model
writes Python in a REPL loop until it can `SUBMIT` an answer. Recursive turns
extend this so the root model can delegate bounded, self-contained subproblems
to child RLMs, each running in its own fresh sandbox. The goal is a delegation
ladder with a hard, flat bound: the root can fan out, children cannot recurse.

## How it works

Recursion is opt-in through the selected TOML profile. The `[rlm]` section of
`config/fleet.toml` exposes `recursion_enabled` plus the limit knobs, which
`src/fleet_rlm/config.py` resolves into the always-positive
`RecursiveRLMOptions` in `src/fleet_rlm/rlm/recursive_calls.py`
(`max_calls`, `max_prompt_chars`, `child_max_iters`, `child_max_llm_calls`,
`child_max_output_chars`, `max_parallel_children`; parallelism capped at 8).

The delegation ladder the root is taught is, cheapest route first:

1. **python**: run code directly in the REPL for deterministic work.
2. **`llm_query` / `llm_query_batched`**: DSPy-native sub-LM calls for one or
   several independent semantic judgments.
3. **`rlm_query`**: hand one bounded subproblem to a child RLM (the tool
   exists even without recursion, falling back to a plain sub-LM predictor
   when a child runtime is unavailable or depth is exceeded).
4. **`rlm_query_batched`** (root only): run several independent child RLMs
   with order-preserving results and bounded fan-out.

Fleet pins `RLM_NATIVE_CHILD_DEPTH = 1` as a product invariant: a child gets
`rlm_query` plus the native sub-LM tools, but never `rlm_query_batched`, and a
child request past depth one is answered by a bounded sub-LM fallback instead
of allocating another sandbox.

Each native child is fully bounded:

- `src/fleet_rlm/daytona/recursive_child_runtime.py`
  (`build_child_runtime_factory`, `ChildRuntimeLease`) gives every call a
  fresh, disposable Daytona sandbox lease with its own volume subpath, owned
  synchronous cleanup, and absence-confirmation on delete.
- LM runtimes are copied for the child (`RLMModelBundle.fork_for_child`) so
  parent and child model state never alias.
- The shared `max_calls` budget is reserved atomically under a lock across the
  whole Turn invocation, including batch reservations, before any sandbox is
  acquired.
- The parent passes authorization fences (`is_authorized`, batch cancel
  events) so a cancelled or finished Turn tears children down promptly.
- Cleanup failures are fatal to the Turn: leaked child runtimes raise
  `ChildRuntimeCleanupError`, and child progress/failure outcomes surface as
  bounded `recursive` status events and span attributes.

```mermaid
graph TD
    ROOT[Root dspy.RLM<br/>daytona sandbox] -->|llm_query| SUB[Sub-LM]
    ROOT -->|rlm_query| CHILD[Child dspy.RLM<br/>fresh sandbox lease]
    CHILD -->|rlm_query past depth 1| FB[Sub-LM fallback<br/>no new sandbox]
    ROOT -->|rlm_query_batched| C1[Child RLM 1 .. n<br/>bounded parallelism]
```

## Integration points

- Profile opt-in: `rlm_recursion_enabled` in `src/fleet_rlm/config.py`, wired
  through composition into the child-runtime factory.
- Monitoring: bounded `recursive` status events flow through the normal
  RuntimeEvent/SSE path, and recursive spans nest under the `fleet_turn` MLflow
  span.
- Metrics: delegation counters accumulate in the shared `DelegationMetrics` for
  routing evaluation (see [Routing evaluation](features--routing-evaluation)).

## Key source files

| Path | Role |
|------|------|
| `src/fleet_rlm/rlm/recursive_calls.py` | `RecursiveRLMExecutor`, `rlm_query` tools, budget locking, depth-one invariant, sub-LM fallback |
| `src/fleet_rlm/rlm/recursive_batch.py` | Order-preserving bounded fan-out and reservation types |
| `src/fleet_rlm/daytona/recursive_child_runtime.py` | Disposable child sandbox leases, adoption of timed-out acquisitions, cleanup |
| `src/fleet_rlm/config.py` | `rlm_recursion_*` profile knobs → `RecursiveRLMOptions` |

## Related pages

- [Recursive calls](systems--rlm-runtime--recursive-calls) — implementation
  and lifecycle details.
- [Profiles and policy](features--profiles-and-policy) — how recursion knobs are
  selected per profile.
