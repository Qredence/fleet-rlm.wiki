# Recursive turns
Active contributors: Zachary BENSALEM, Zochory


## Purpose

A normal Turn runs one native RLM in one Daytona runtime. With recursion
enabled, the Root can delegate bounded semantic subproblems to child RLMs,
including ordered batches. Child content stays private; Root receives only
bounded answers and structural progress.

## How it works

`config/fleet.toml` enables recursion in the committed
`daytona-recursive` policy. `src/fleet_rlm/config/loader.py` projects the
policy into `RecursiveRLMOptions` in
`src/fleet_rlm/rlm/recursion.py`. Current limits are four child calls,
50,000 delegated prompt characters, eight child iterations, twelve child LM
calls, 4,000 child output characters, and five concurrent batch workers.

The route ladder is:

1. Python/REPL for deterministic computation.
2. `llm_query` or `llm_query_batched` for bounded semantic judgments.
3. `rlm_query` for one iterative child subproblem.
4. `rlm_query_batched` for independent iterative subproblems.

`RLM_NATIVE_CHILD_DEPTH = 1` is a code invariant. A child request beyond that
depth uses a bounded Sub-LM fallback and does not create a grandchild Sandbox.

Each native child obtains a fresh `ChildRuntimeLease` from
`src/fleet_rlm/daytona/recursive_child_runtime.py`, copies the Root/Sub model
runtimes through `RLMModelBundle.fork_for_child()`, and closes the lease before
returning. Child prompts are reserved under a shared lock before execution.
Batch failures cancel queued work and retain running futures until the cleanup
boundary. Cleanup failure or pending ownership blocks Root success.

```mermaid
graph TD
    Root["Root dspy.RLM"] --> Single["rlm_query"]
    Root --> Batch["rlm_query_batched"]
    Single --> Lease["ChildRuntimeLease"]
    Batch --> Lease
    Lease --> Child["fresh child RLM"]
    Child --> Answer["bounded answer"]
    Child -->|depth > 1| Fallback["Sub-LM fallback"]
    Answer --> Root
```

## Integration points

- Implementation: [Recursive calls](systems--rlm-runtime--recursive-calls).
- Provider leases: `src/fleet_rlm/daytona/recursive_child_runtime.py`.
- Policy: [Profiles and policy](features--profiles-and-policy).
- Evidence: [Routing evaluation](features--routing-evaluation).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/recursion.py` | Recursive executor, budgets, batching, and metrics |
| `src/fleet_rlm/rlm/program.py` | Deadline-bound Root/Sub model copies |
| `src/fleet_rlm/daytona/recursive_child_runtime.py` | Child Sandbox leases and cleanup |
| `src/fleet_rlm/config/loader.py` | Policy projection into child options |
