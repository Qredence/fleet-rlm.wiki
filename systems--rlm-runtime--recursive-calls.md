# Recursive calls
Active contributors: Zachary BENSALEM

Fleet's recursive surface is the host Tool `rlm_query`. It is optional per
prepared Run and deliberately bounded: one native child RLM level, followed by
a plain Sub-LM fallback for deeper requests. The fixed depth invariant is
`RLM_NATIVE_CHILD_DEPTH = 1`; it is not an operator-selectable
`max_depth` setting.

## Root-to-child flow

```mermaid
sequenceDiagram
    participant Root as Root dspy.RLM
    participant Tool as rlm_query
    participant Factory as ChildRuntimeFactory
    participant Child as Fresh child RLM
    participant Sub as Sub LM fallback

    Root->>Tool: bounded prompt=selected slice
    Tool->>Factory: authorize + acquire(call index)
    Factory-->>Tool: dedicated child interpreter lease
    Tool->>Child: child(lease.interpreter, prompt=...)
    Child-->>Tool: typed answer
    Tool->>Factory: strict close lease
    Tool-->>Root: redacted completion metadata + answer
    Root->>Tool: deeper child request
    Tool->>Sub: bounded prompt, no new interpreter
    Sub-->>Tool: typed answer
```

`src/fleet_rlm/rlm/runner.py`
adds the recursive executor only when
`DelegationPolicy.recursive_options.enabled` is true and a child runtime
factory is available. It also adds recursion-specific Signature guidance.
Normal Daytona policy omits both `rlm_query` and that guidance; the recursive
profile enables the feature.

## Child contract and budgets

`RecursiveRLMExecutor` exposes a `dspy.Tool` named `rlm_query`. Its input is
one trimmed, non-empty prompt bounded by `max_prompt_chars` (default 50,000).
The shared invocation budget defaults to four calls. The Tool description
requires a self-contained selected slice; it must not forward the complete
Turn, Session History, Attachment, or Workspace document.

Each native child uses
`RecursiveSubtaskSignature` (`prompt -> answer`) with child limits of eight
iterations, twelve LLM calls, and 4,000 output characters by default. The
child receives only the `rlm_query` Tool again, not the root's file, Memory,
Attachment, or host capability Tools. This keeps the child scope narrow and
prevents accidental recursive capability expansion.

The child result is validated by the same typed `prediction_result()` path with
schema ID `fleet.recursive-subtask`. Public Tool output contains only bounded
metadata: call index, recursive depth, child iterations, and termination mode.
The delegated prompt and returned answer are not copied into Tool Event views
or recursive status messages.

## Depth fallback

At child depth one, the executor acquires a native child runtime and invokes a
fresh `dspy.RLM` with the leased interpreter. If that child calls `rlm_query`
again, the nested executor observes depth two and uses `_plain_sub_lm()`
instead. The fallback uses a bounded `dspy.Predict` with
`RecursiveSubtaskSignature`; it does not allocate another Sandbox or
interpreter. The summary records `depth_fallback_count` and termination mode
`depth_fallback`.

This fallback is not a recursive native RLM and does not preserve a second
interpreter state. It is the explicit bounded answer path after the one native
child level.

## Daytona lease and cleanup

`src/fleet_rlm/daytona/recursive_child_runtime.py`
implements the provider-neutral `ChildRuntimeLease` for Daytona. Acquisition:

1. Checks current Run authority.
2. Acquires a Daytona admission permit before allocation.
3. Creates an ephemeral child Sandbox mounted at the same Workspace Volume
   under a call-specific recursive-child subpath.
4. Builds a fresh `DaytonaCodeInterpreter` and synchronous bridge.
5. Returns the interpreter and a lease-owned close operation.

The close operation strictly shuts down the interpreter, purges only regular
files under the child mount, deletes the child Sandbox, and releases the
admission permit. It attempts every cleanup stage and reports
`ChildRuntimeCleanupError` if cleanup cannot be proved complete. A cleanup
failure after an otherwise successful child is fatal to the root execution;
the root cannot commit an outcome with an uncertain child resource state.

The child factory re-checks authority before admission, after admission,
after Sandbox creation, and before the child call. Revocation stops new
allocation, cleans partial allocation, and prevents the returned child answer
from being accepted.

## Runtime evidence

Recursive calls are represented using the ordinary Tool event lifecycle plus
bounded `status` details:

- `recursive / child_started`: call index and depth.
- `tool.started`: `prompt_count` and `prompt_chars` only.
- `tool.completed`: completion metadata only.
- `recursive / child_completed` or `child_failed`: duration, cleanup status,
  and a closed failure category when applicable.

`RecursiveCallSummary` records call count, delegated prompt character totals,
maximum prompt size, child iterations, fallback count, and termination modes.
It intentionally does not retain prompt or answer bodies. MLflow spans use the
same bounded metadata and fail-soft tracing policy.

Key sources:

- `src/fleet_rlm/rlm/recursive_calls.py`
- `src/fleet_rlm/rlm/child_runtime.py`
- `src/fleet_rlm/daytona/recursive_child_runtime.py`
- `src/fleet_rlm/daytona/provisioning.py`

Focused tests:

- `tests/unit/backend/rlm/test_recursive_calls.py`
- `tests/unit/backend/rlm/test_recursive_runner_flow.py`
- `tests/unit/backend/daytona/test_recursive_child_runtime.py`

See [DSPy contract](systems--rlm-runtime--dspy-contract) for native history and output behavior,
[interpreter contract](systems--rlm-runtime--interpreter-contract) for the child interpreter
seam, and [events and Tools](systems--rlm-runtime--events-and-tools) for redaction and guards.
