# Recursive calls
Active contributors: Zachary BENSALEM


`RecursiveRLMExecutor` in `src/fleet_rlm/rlm/recursive_calls.py` lets the Root RLM delegate bounded subproblems to fresh child RLMs. The Root receives the `rlm_query` and `rlm_query_batched` Tools; a child receives only `rlm_query` plus the native semantic sub-LM tools. Fleet supports exactly one native recursive child level (`RLM_NATIVE_CHILD_DEPTH = 1`), after which a request falls back to a bounded Sub-LM answer and never allocates another child sandbox. See the [Recursive turns feature](features--recursive-turns) for the operator-facing policy.

## Purpose

- Give the Root a bounded delegation path for self-contained subproblems that need their own iterative Python exploration.
- Reserve the shared call budget atomically under a lock, bound prompts, and cap sibling concurrency.
- Isolate each child with a copied LM runtime and a fresh disposable Sandbox lease.
- Treat child outputs as evidence, never final answers; Root verifies and remains the only `SUBMIT` authority.

## Directory layout

```
src/fleet_rlm/rlm/
├── recursive_calls.py        # RecursiveRLMExecutor, options, budget, depth fallback
├── recursive_batch.py        # run_reserved_batch, RecursiveCallReservation
├── child_runtime.py          # ChildRuntimeFactory / ChildRuntimeLease protocol
├── delegation_metrics.py     # thread-safe delegation counters
├── routing_eval.py           # routing classification and scoring
└── provider_probe.py         # Root LM compatibility probe
src/fleet_rlm/daytona/
└── recursive_child_runtime.py  # disposable child Sandboxes, admission, cleanup
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `RecursiveRLMExecutor` | `src/fleet_rlm/rlm/recursive_calls.py` | Creates `rlm_query` / `rlm_query_batched` Tools and runs child calls |
| `RecursiveRLMOptions` | `src/fleet_rlm/rlm/recursive_calls.py` | `enabled`, `max_calls`, `max_prompt_chars`, `child_max_*`, `max_parallel_children` |
| `RecursiveSubtaskSignature` | `src/fleet_rlm/rlm/recursive_calls.py` | Child signature: bounded `prompt` in, concise `answer` out |
| `ChildRuntimeFactory` / `ChildRuntimeLease` | `src/fleet_rlm/rlm/child_runtime.py` | Provider-neutral lease protocol for a child interpreter plus owned cleanup |
| `RecursiveCallReservation` | `src/fleet_rlm/rlm/recursive_batch.py` | One reserved child slot with prompt, call index, and depth |
| `run_reserved_batch` | `src/fleet_rlm/rlm/recursive_batch.py` | Bounded ThreadPool fan-out with input-order results |
| `DelegationMetrics` | `src/fleet_rlm/rlm/delegation_metrics.py` | Thread-safe role/depth counters and recursion aggregates |
| `RLMModelBundle.fork_for_child` | `src/fleet_rlm/rlm/model_bundle.py` | Copies Root/Sub runtimes and binds every child LM call to the deadline |

Defaults come from `[defaults.rlm]` in `config/fleet.toml`: `recursion_enabled = false`, `recursion_max_calls = 4`, `recursion_max_prompt_chars = 50000`, `recursion_child_max_iterations = 8`, `recursion_child_max_llm_calls = 12`, `recursion_child_max_output_chars = 4000`, `recursion_max_parallel_children = 2`. The `daytona-recursive` profile flips `recursion_enabled = true` and is the default profile.

## How it works

A child call reserves budget first, then runs in the synchronous DSPy worker. Batch calls submit already-reserved slots to a bounded `ThreadPoolExecutor`; results preserve input order. Every child lease is closed in a `finally` before Root code continues, and a failed or timed-out batch keeps running workers quarantined under `wait_owned` until their leases are released.

```mermaid
graph TD
    ROOT[Root dspy.RLM<br/>src/fleet_rlm/rlm/recursive_calls.py] -->|rlm_query / rlm_query_batched| EX[RecursiveRLMExecutor]
    EX -->|reserve call budget under lock| BUDGET[Shared _RecursiveState<br/>max_calls=4, prompt bound]
    EX -->|fork_for_child| LMC[Copied child LM runtimes<br/>deadline-bound timeout]
    EX -->|ChildRuntimeFactory(call_index)| LEASE[ChildRuntimeLease<br/>src/fleet_rlm/daytona/recursive_child_runtime.py]
    LEASE -->|admission permit + ephemeral sandbox + volume subpath| SBX[Fresh child Sandbox]
    EX -->|child dspy.RLM<br/>child_max_iterations=8| CHILD[Child RLM<br/>RecursiveSubtaskSignature]
    CHILD -->|rlm_query only| CEX[Child RecursiveRLMExecutor]
    CEX -->|depth > 1?| FB[Depth fallback<br/>bounded Sub-LM answer]
    CHILD -->|typed SUBMIT| EVIDENCE[Concise child answer]
    EVIDENCE --> ROOT
    ROOT -->|verify + synthesize| SUBMIT[Root SUBMIT]
    EX --> MET[DelegationMetrics<br/>src/fleet_rlm/rlm/delegation_metrics.py]
    MET --> TRACE[MLflow spans + Routing evaluation<br/>src/fleet_rlm/rlm/routing_eval.py]
```

`run_reserved_batch` (in `src/fleet_rlm/rlm/recursive_batch.py`) caps workers at `max_parallel_children`, waits with a deadline, cancels queued work on the first failure, and returns answers in input order. Running Python threads cannot be force-cancelled, so each running worker keeps its lease until its deadline-bound LM call exits; `RecursiveRLMExecutor.wait_owned` is the blocking seam Run cleanup calls off the event loop before releasing the parent Run's resources.

## Child lease lifecycle

The Daytona implementation `build_child_runtime_factory` in `src/fleet_rlm/daytona/recursive_child_runtime.py` acquires an admission permit, creates an ephemeral sandbox with a workspace-scoped volume subpath (`recursive_child_volume_subpath(workspace_id, run_id, call_index)`), and wraps a fresh `DaytonaCodeInterpreter` in a `ChildRuntimeLease`. Closing the lease purges regular files under the mount, deletes the sandbox, and releases the permit. Late acquisitions and quarantined workers are adopted into a late-cleanup lane so a timed-out provider future cannot orphan a Sandbox or permit. Cleanup failures surface as `ChildRuntimeCleanupError` before the Root commit. Child authorization is rechecked at every boundary via the live Run-authority fence.

## Evidence and delegation metrics

`RecursiveCallSummary` aggregates call count, delegated and maximum prompt characters, child iterations, depth-fallback count, termination modes, and batch facts. `DelegationMetrics` records root/sub LM calls by depth, recursive child/batch call counts, children started/completed, `peak_child_concurrency`, latency, and token totals; `snapshot().as_dict()` feeds MLflow trace outputs without retaining any content.

The routing evaluation in `src/fleet_rlm/rlm/routing_eval.py` measures the delegation ladder from owned public facts only (Tool observations, recursive summaries, sandbox counts, latency, answer text), never from prompts or chain-of-thought. Six curated scenarios (`CURATED_ROUTING_SCENARIOS`) cover `python_native`, `semantic_single`, `semantic_batched`, `recursive_child`, `recursive_batch`, and `recursive_depth_fallback`; `classify_routing_facts` maps observable facts back to a route and `summarize_scores` reports answer correctness separately from routing efficiency. See [Routing evaluation](features--routing-evaluation).

The provider probe in `src/fleet_rlm/rlm/provider_probe.py` uses the same machinery to check that a configured Root LM can complete a multi-step recursive RLM sequence: at least three REPL iterations, an exercised `rlm_query` child call, and a typed `SUBMIT` answer, otherwise `RLMProviderContractError`.

## Integration points

- `TurnCoordinator` supplies `DelegationPolicy` (child runtime factory, options, metrics) through `RLMExecutionContext.delegation`, enabled by the `recursion_enabled` profile setting; see [Turn pipeline](systems--turn-pipeline).
- `RLMRunner._start_worker` constructs the executor only when recursion is enabled, injects `rlm_query`/`rlm_query_batched` as observed Tools, and adds `executor.wait_owned` as a blocking ownership waiter before Run resources release.
- The [Daytona runtime](systems--daytona-runtime) provides `build_child_runtime_factory`; children mount a workspace-scoped volume subpath, so durable state survives each disposable sandbox.
- Metrics and routing evidence surface through MLflow trace outputs and the routing evaluation feature; see [Routing evaluation](features--routing-evaluation).

## Entry points for modification

- Recursion limits: `config/fleet.toml` `[defaults.rlm]`, surfaced through `RecursiveRLMOptions`.
- Child behavior: `RecursiveRLMExecutor` in `src/fleet_rlm/rlm/recursive_calls.py` and `RecursiveSubtaskSignature`.
- Batch scheduling: `run_reserved_batch` in `src/fleet_rlm/rlm/recursive_batch.py`.
- Child sandbox acquisition and cleanup: `build_child_runtime_factory` in `src/fleet_rlm/daytona/recursive_child_runtime.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/recursive_calls.py` | Executor, budget reservation, child construction, depth fallback |
| `src/fleet_rlm/rlm/recursive_batch.py` | Bounded ThreadPool batch scheduling and reservations |
| `src/fleet_rlm/rlm/child_runtime.py` | Provider-neutral child lease protocol |
| `src/fleet_rlm/daytona/recursive_child_runtime.py` | Disposable Daytona child runtimes and cleanup |
| `src/fleet_rlm/rlm/delegation_metrics.py` | Thread-safe delegation counters |
| `src/fleet_rlm/rlm/routing_eval.py` | Routing classification and scoring from public evidence |
| `src/fleet_rlm/rlm/provider_probe.py` | Root LM compatibility probe |
| `src/fleet_rlm/rlm/model_bundle.py` | `fork_for_child` runtime copies and deadline binding |

Unit coverage: `tests/unit/backend/rlm/test_recursive_calls.py`, `test_recursive_runner_flow.py`, `test_delegation_metrics.py`, `test_routing_eval.py`, and `tests/unit/backend/daytona/test_recursive_child_runtime.py`. Related: [DSPy contract](systems--rlm-runtime--dspy-contract), [RLM runtime overview](systems--rlm-runtime).
