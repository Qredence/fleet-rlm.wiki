# Recursive turns
Active contributors: Zachary BENSALEM

Recursive execution is an opt-in capability of the
`daytona-recursive` profile. The Root RLM receives an `rlm_query` Tool for
bounded, self-contained subproblems. Each native child gets a fresh RLM and a
dedicated child runtime; the child returns a concise answer to Root code.

## Isolation model

```mermaid
flowchart TD
    R["Root RLM<br/>depth 0"] -->|rlm_query(prompt=...)| F["RecursiveRLMExecutor"]
    F --> C["Fresh child RLM<br/>depth 1"]
    C --> S["Dedicated Daytona Sandbox"]
    S --> V["recursive/<workspace>/<run>/<call>"]
    C --> A["bounded answer"]
    A --> R
    C -->|nested rlm_query| B["Sub-LM fallback<br/>no second Sandbox"]
```

The child receives only the selected prompt. It does not receive the complete
Turn, Session history, Attachments, Workspace, Fleet host Tools, or
credentials. Its Volume scope is a sibling path:

```text
recursive/<workspace-id>/<run-id>/<call-index>
```

It cannot reach the Root mount at `workspaces/<workspace-id>`. The child
runtime lease closes its interpreter and Sandbox before returning to Root. A
cleanup failure is an execution failure, not a successful answer with a
warning.

## Bounds and depth

Each invocation enforces:

- positive `recursion_max_calls` shared across the Root invocation;
- `recursion_max_prompt_chars`;
- `recursion_child_max_iterations`;
- `recursion_child_max_llm_calls`;
- `recursion_child_max_output_chars`; and
- the absolute Turn deadline and Run authority fence.

Native child depth is a fixed product invariant:
`RLM_NATIVE_CHILD_DEPTH = 1`. If a depth-one child asks for another
`rlm_query`, Fleet uses the bounded Sub LM fallback without allocating another
Sandbox. This is reported as `depth_fallback`, not silently treated as another
native child.

Invalid, blank, overlong, budget-exhausted, unauthorized, or timed-out prompts
fail before or during child execution with closed public failure handling.
After cancellation or claim revocation, authorization is rechecked before
allocation, before execution, and before accepting the answer.

## User-visible evidence

The Root stream exposes metadata-only Tool views and recursive statuses:

```text
status phase=recursive status=child_started
  call_index=1 recursive_depth=1
status phase=recursive status=child_completed
  call_index=1 recursive_depth=1 duration_ms=... cleanup_status=completed
```

It does not expose the delegated prompt text or child chain-of-thought.
Usage/tracing records bounded call count, prompt character totals, child
iterations, termination mode, and depth fallback count. The Root answer and
durable Turn Commit follow the normal lifecycle.

## Policy and fallback

The default `daytona` profile omits the recursive Tool and guidance. The
recursive profile enables it; this is not a per-request toggle. A recursive
request without a child runtime factory fails closed. A child can terminate
through typed submit or a bounded native extraction fallback. The Sub LM depth
fallback is deliberately not a second native interpreter.

## Source and tests

| Responsibility | Full repository-root path |
| --- | --- |
| Recursive executor and fixed depth | `src/fleet_rlm/rlm/recursive_calls.py` |
| Root Tool injection and execution | `src/fleet_rlm/rlm/runner.py` |
| Child runtime factory and cleanup | `src/fleet_rlm/daytona/recursive_child_runtime.py` |
| Recursive Volume path rules | `src/fleet_rlm/daytona/provisioning.py` |
| Profile-to-options mapping | `src/fleet_rlm/composition/common.py` |
| Recursive policy | `config/fleet.toml` |
| Executor tests | `tests/unit/backend/rlm/test_recursive_calls.py` |
| Runner flow tests | `tests/unit/backend/rlm/test_recursive_runner_flow.py` |
| Live isolation proof | `tests/live/backend/test_phase2_daytona_recursive.py` |
