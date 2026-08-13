# Recursive turns
Active contributors: Zachary BENSALEM


A recursive turn lets the Root RLM delegate a self-contained subproblem to a fresh child RLM running in its own Daytona Sandbox. Recursion is off by default and gated by policy. When enabled, the Root uses a bounded delegation ladder, reserves a shared call budget under a lock, and only submits after it verifies and synthesizes the child's evidence itself.

## Purpose

The Root model solves a Turn by iterating in a Python REPL. Some subproblems are semantic judgments (a Sub-LM handles these), but others need their own iterative Python exploration that would clutter the Root's REPL context. Recursive turns exist so the Root can isolate that work in a child RLM, get back a concise verified answer, and keep the Root context small. Each child runs one native level deep with bounded budgets, so recursion cannot grow unbounded.

## Delegation ladder

The Root chooses between ordered capabilities from cheapest to most expensive:

1. Python/REPL code for deterministic search, parsing, aggregation, and verification.
2. `llm_query(prompt=...)` for one bounded semantic judgment a Sub-LM answers.
3. `llm_query_batched(prompts=...)` for two or more independent bounded judgments.
4. `rlm_query(prompt=...)` for a self-contained subproblem that needs iterative Python, running a native child RLM.
5. Root-only `rlm_query_batched(prompts=...)` for independent subproblems where each needs its own iterative exploration, run as an ordered isolated batch.

This decision tree lives in `src/fleet_rlm/rlm/routing_eval.py`. The recursive primitives (`rlm_query`, `rlm_query_batched`) are absent from the normal `daytona` profile and only present under `daytona-recursive`.

```mermaid
flowchart TD
    ROOT[Root dspy.RLM + interpreter] -->|Python/REPL| PY[deterministic compute]
    ROOT -->|llm_query| SUB1[Sub-LM single judgment]
    ROOT -->|llm_query_batched| SUBB[Sub-LM independent batch]
    ROOT -->|rlm_query| CHILD[RecursiveRLMExecutor]
    ROOT -->|rlm_query_batched| BATCH[RecursiveRLMExecutor ordered batch]
    CHILD --> CHD[child RLM, fresh Sandbox lease]
    BATCH --> CHB[children, peak concurrency capped]
    CHD --> FALLBACK{beyond depth 1?}
    FALLBACK -->|yes| SUBF[Sub-LM fallback, no new Sandbox]
    CHD --> EVID[child evidence]
    BATCH --> EVID
    EVID --> VERIFY[Root verifies + synthesizes before SUBMIT]
```

## Child RLM execution

`RecursiveRLMExecutor` lives in `src/fleet_rlm/rlm/recursive_calls.py` and uses helpers in `recursive_batch.py` and `child_runtime.py`. Product invariants here are owned in code, not exposed as operator knobs:

- `RLM_NATIVE_CHILD_DEPTH = 1`: a child is exactly one native level deep and never spawns grandchildren.
- Each child gets a copied DSPy Root/Sub runtime bundle and a fresh per-child Daytona Sandbox lease through the child runtime factory.
- A real child mounts the same Volume ID only at the private sibling scope `recursive/<workspace-id>/<run-id>/<call-index>`, never at the Root's `workspaces/<workspace-id>` scope. It receives no history, Workspace, Attachment, Artifact, Skill, broker, or credential capability. Its scope is purged and its Sandbox deleted before a successful Root Turn can commit.
- The shared recursive budget is reserved atomically under a lock, so parallel children cannot overspend the Root's allowance.
- A child request beyond depth one uses the bounded Sub-LM fallback and never allocates another child Sandbox.

The child returns bounded evidence: its answer, iteration count, termination mode, and prompt size. The Root verifies and synthesizes that evidence before it submits. A `RecursiveCallSummary` aggregates `call_count`, `delegated_prompt_chars`, `maximum_prompt_chars`, `child_iterations`, `depth_fallback_count`, `termination_modes`, `recursive_batch_calls`, children started and completed, and `peak_child_concurrency`. These flow into the delegation metrics used by the routing evaluation.

## Budgets and concurrency

Recursion settings live under `[defaults.rlm]` in `config/fleet.toml`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `recursion_enabled` | `false` | Master switch; `daytona-recursive` sets it true. |
| `recursion_max_calls` | `4` | Total recursive calls a Root Turn may make. |
| `recursion_max_prompt_chars` | `50000` | Cap on delegated prompt characters. |
| `recursion_child_max_iterations` | `8` | Iterations allowed per child. |
| `recursion_child_max_llm_calls` | `12` | LM calls allowed per child. |
| `recursion_child_max_output_chars` | `4000` | Output bound per child. |
| `recursion_max_parallel_children` | `2` | Peak parallel children (capped at 8). |

`RecursiveRLMOptions` in `src/fleet_rlm/rlm/recursive_calls.py` validates these and rejects a parallel-child cap above 8.

## Evidence flow

Child observations surface as transport-neutral events on the same streaming path as Root work, and the routing evaluator classifies the Turn from public Tool facts (tool counts, native child depth, recursion depth, prompt size, latency, sandbox count) without reading private model prompts or chain-of-thought. See [Routing evaluation](features--routing-evaluation) for how this ladder is measured.

## Integration points

- The recursive primitives are registered only under the selected policy's recursion settings; see [Profiles and policy](features--profiles-and-policy).
- Live proof of recursion runs through `tests/unit/backend/rlm/` and `tests/live/backend/test_daytona_recursive_batch.py`.

## Entry points for modification

- Change ladder behavior or budgets in `src/fleet_rlm/rlm/recursive_calls.py`.
- Adjust batch reservation and execution in `src/fleet_rlm/rlm/recursive_batch.py`.
- Change child runtime construction and lease lifecycle in `src/fleet_rlm/rlm/child_runtime.py`.
- Tune recursion settings in the `[defaults.rlm]` and profile sections of `config/fleet.toml`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/recursive_calls.py` | `RecursiveRLMExecutor`, `RecursiveRLMOptions`, `RecursiveCallSummary`. |
| `src/fleet_rlm/rlm/recursive_batch.py` | Ordered batch reservation and execution. |
| `src/fleet_rlm/rlm/child_runtime.py` | Child runtime construction and lease lifecycle. |
| `src/fleet_rlm/rlm/delegation_metrics.py` | Thread-safe delegation metrics for recursion. |
| `src/fleet_rlm/rlm/routing_eval.py` | Routing decision tree and classification. |
| `config/fleet.toml` | Recursion settings under `[defaults.rlm]` and profiles. |
| `tests/live/backend/test_daytona_recursive_batch.py` | Live recursive batch proof. |

See [Turn execution](features--turn-execution) for the non-recursive lifecycle a recursive Turn extends, and [Routing evaluation](features--routing-evaluation) for how delegation is measured.
