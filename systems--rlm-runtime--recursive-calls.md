# Recursive calls
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/rlm/recursion.py` implements bounded child RLM execution. When
the selected policy enables recursion, the Root receives `rlm_query(prompt)`
and Root-only `rlm_query_batched(prompts)`. Each native child uses a fresh
interpreter lease and copied deadline-bound model runtimes. The implementation
returns bounded answer evidence to Root and keeps child content out of public
Runtime Events.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `RecursiveRLMExecutor` | `src/fleet_rlm/rlm/recursion.py` | Owns recursive tools and one invocation's shared state. |
| `RecursiveRLMOptions` | `src/fleet_rlm/rlm/recursion.py` | Child call, prompt, iteration, LM-call, output, and concurrency limits. |
| `RLM_NATIVE_CHILD_DEPTH` | `src/fleet_rlm/rlm/recursion.py` | Fixed native child depth of one. |
| `RecursiveSubtaskSignature` | `src/fleet_rlm/rlm/recursion.py` | Prompt-only child signature. |
| `RecursiveSessionSubtaskSignature` | `src/fleet_rlm/rlm/recursion.py` | Child signature with committed Session snapshot inputs. |
| `RecursiveCallSummary` | `src/fleet_rlm/rlm/recursion.py` | Bounded counts and termination evidence. |
| `DelegationMetrics` | `src/fleet_rlm/rlm/recursion.py` | Thread-safe content-free role/depth metrics. |
| `ChildRuntimeLease` | `src/fleet_rlm/rlm/recursion.py` | Provider-neutral child interpreter and cleanup protocol. |
| `run_reserved_batch()` | `src/fleet_rlm/rlm/recursion.py` | Bounded concurrent execution for reserved child calls. |

## Configuration

The committed `[defaults.rlm]` policy enables recursion with:

- `recursion_max_calls = 4`;
- `recursion_max_prompt_chars = 50000`;
- `recursion_child_max_iters = 8`;
- `recursion_child_max_llm_calls = 12`;
- `recursion_child_max_output_chars = 4000`;
- `recursion_max_parallel_children = 5`.

The one native child level is a code invariant, not a policy knob. The Root
budget remains `max_iters = 12`, `max_llm_calls = 32`, and
`max_output_chars = 6000`.

## How it works

```mermaid
graph TD
    Root["Root dspy.RLM"] -->|rlm_query or batch| Executor["RecursiveRLMExecutor"]
    Executor --> Reserve["reserve shared call budget"]
    Reserve --> Factory["ChildRuntimeFactory"]
    Factory --> Lease["ChildRuntimeLease"]
    Lease --> Child["fresh child dspy.RLM"]
    Child --> Answer["validated bounded answer"]
    Answer --> Root
    Child -->|depth beyond one| Fallback["bounded Sub-LM fallback"]
    Lease --> Close["close before returning"]
    Close --> Gate["cleanup gates Root success"]
```

1. Prompts are trimmed, required to be non-empty text, and bounded. A batch
   reserves all slots before any child starts, so `call_count` is an auditable
   reservation count.
2. A depth-one child obtains a provider-neutral lease, calls
   `RLMModelBundle.fork_for_child(deadline=...)`, and builds a native RLM with
   `RecursiveSubtaskSignature` or the Session-snapshot signature. The child can
   use `rlm_query` for the fallback path but never receives the Root-only batch
   tool.
3. A deeper request does not create a grandchild Sandbox. It runs one bounded
   Sub-LM `dspy.Predict` call and increments `depth_fallback_count`.
4. `run_reserved_batch()` uses a bounded `ThreadPoolExecutor`, preserves input
   order, cancels queued work on failure, and retains still-running futures
   under the cleanup boundary. Provider contexts and MLflow spans propagate
   into child workers.
5. Every lease close runs in a `finally` path. Cleanup failure or pending
   child ownership is recorded and causes `raise_if_cleanup_failed()` to reject
   Root success. `wait_owned()` drains retained workers before parent resources
   release.
6. Root receives only the child's bounded answer and structural recursive
   status. `RecursiveCallSummary` and `DelegationMetricsSnapshot` retain counts,
   latency, token totals, starts/completions, fallback count, and peak
   concurrency, never prompts or answers.

## Integration points

- `RLMRunner` installs the tools in the prepared execution spec; see
  [RLM runtime](systems--rlm-runtime).
- Daytona supplies child leases through
  `src/fleet_rlm/daytona/recursive_child_runtime.py`; see
  [Daytona runtime](systems--daytona-runtime).
- Root instructions and policy projection are in `src/fleet_rlm/rlm/program.py`
  and [Profiles and policy](features--profiles-and-policy).
- Child evidence uses the same event guards described in
  [Events and tools](systems--rlm-runtime--events-and-tools).

## Entry points for modification

- Change limits in `RecursiveRLMOptions` and the `[defaults.rlm]` policy.
- Change batch retention and cleanup in `src/fleet_rlm/rlm/recursion.py`.
- Change depth behavior only as a product-level change because the depth
  invariant is embedded in instructions, signatures, and cleanup.
- Add a provider by implementing the `ChildRuntimeLease` protocol without
  coupling the executor to Daytona.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/recursion.py` | Executor, child signatures, budgets, batching, and cleanup |
| `src/fleet_rlm/rlm/program.py` | Model copies and native program construction |
| `src/fleet_rlm/daytona/recursive_child_runtime.py` | Daytona child runtime factory |
| `src/fleet_rlm/rlm/result.py` | Child output and failure safety |
