# Recursive calls

Active contributors: Zachary BENSALEM, Zochory

## Purpose

`src/fleet_rlm/rlm/recursive_calls.py`, `src/fleet_rlm/rlm/recursive_batch.py`, and `src/fleet_rlm/rlm/child_runtime.py` implement bounded recursive child RLM execution. When the selected TOML profile enables recursion, the Root RLM gains `rlm_query(prompt)` and the Root-only `rlm_query_batched(prompts)` tools. Each call provisions a fresh native child `dspy.RLM` behind a dedicated child runtime lease, returns the child's verified answer to Root as evidence, and strictly cleans up before Root may commit. User-facing behavior is covered in [Recursive turns](features--recursive-turns); this page covers the implementation.

## Directory layout

```
src/fleet_rlm/rlm/
├── recursive_calls.py   # RecursiveRLMExecutor, RecursiveRLMOptions, RecursiveCallSummary, RLM_NATIVE_CHILD_DEPTH
├── recursive_batch.py   # run_reserved_batch: bounded ThreadPool scheduling for reserved child work
└── child_runtime.py     # ChildRuntimeLease protocol, ChildRuntimeFactory, cleanup/authorization errors
```

## Key abstractions

| Type / function | File | One-line description |
|---|---|---|
| `RecursiveRLMExecutor` | `src/fleet_rlm/rlm/recursive_calls.py` | Owns the `rlm_query` / `rlm_query_batched` DSPy tools and one invocation's shared recursion state |
| `RecursiveRLMOptions` | `src/fleet_rlm/rlm/recursive_calls.py` | Invocation limits: `max_calls`, `max_prompt_chars`, child iteration/LM/output budgets, `max_parallel_children` (hard-capped at 8) |
| `RecursiveCallSummary` | `src/fleet_rlm/rlm/recursive_calls.py` | Bounded aggregate evidence: call count, prompt chars, child iterations, termination modes, delegation metrics snapshot |
| `RLM_NATIVE_CHILD_DEPTH = 1` | `src/fleet_rlm/rlm/recursive_calls.py` | Product invariant: exactly one native child level; deeper requests use a plain Sub-LM fallback |
| `RecursiveSubtaskSignature` | `src/fleet_rlm/rlm/recursive_calls.py` | `prompt` in, `answer` out; the only signature a child RLM runs |
| `_RecursiveState` | `src/fleet_rlm/rlm/recursive_calls.py` | Shared mutable counters guarded by an `RLock`, plus pending batch futures and a fatal cleanup slot |
| `run_reserved_batch()` | `src/fleet_rlm/rlm/recursive_batch.py` | Bounded fan-out executor with all-or-nothing failure and running-worker retention |
| `RecursiveCallReservation` | `src/fleet_rlm/rlm/recursive_batch.py` | One pre-reserved child slot with its prompt and call index |
| `ChildRuntimeLease` | `src/fleet_rlm/rlm/child_runtime.py` | Provider-neutral protocol: one interpreter plus a strictly owned `close()` |
| `ChildRuntimeFactory` | `src/fleet_rlm/rlm/child_runtime.py` | `Callable[[int], ChildRuntimeLease]`; call index is the only argument |
| `ChildRuntimeCleanupError` / `ChildRuntimeAuthorizationError` | `src/fleet_rlm/rlm/child_runtime.py` | Typed failures that gate Root commit |

## How it works

```mermaid
graph TD
    root[Root dspy.RLM] -->|rlm_query| exec[RecursiveRLMExecutor]
    root -->|rlm_query_batched| exec
    exec -->|reserve under lock| budget[(shared call budget)]
    exec -->|factory call-index| lease[ChildRuntimeLease]
    lease --> fork[fork_for_child copied LMs]
    fork --> child[Child dspy.RLM depth 1]
    child -->|depth > 1 attempt| fallback[plain Sub LM answer]
    child -->|Prediction| pr[prediction_result]
    pr --> evidence[bounded answer text]
    evidence --> root
    exec --> close[lease.close]
    close --> gate[raise_if_cleanup_failed gates Root commit]
```

1. **Reservation.** `_validate_recursive_prompt()` trims and bounds the prompt (`max_prompt_chars`). `_reserve_call_indexes()` atomically checks and consumes the shared budget under `_RecursiveState.lock`: if `reserved + new > max_calls`, the tool raises `RuntimeError("recursive call budget exhausted")`. `RecursiveCallSummary.call_count` therefore counts reservations, an upper bound provable without content.
2. **Child construction.** Depth 1 acquires a lease from the injected `ChildRuntimeFactory`; `models.fork_for_child(deadline=...)` in `src/fleet_rlm/rlm/model_bundle.py` calls DSPy `lm.copy(num_retries=0)` and requires an isolated runtime (returning `self` is an error), then wraps `forward`/`aforward` so every child LM call inherits the Turn's remaining deadline. A nested executor shares the parent's `_RecursiveState` and metrics; the child itself receives `rlm_query` (for the fallback path) but never `rlm_query_batched`, which is Root-only.
3. **One native depth.** `RLM_NATIVE_CHILD_DEPTH = 1` means a child asking to recurse again (`child_depth > 1`) takes `_run_depth_fallback()`: one bounded `dspy.Predict(RecursiveSubtaskSignature)` against the Sub LM, counted in `depth_fallback_count`. No grandchild sandbox exists.
4. **Batched fan-out.** `rlm_query_batched` validates and reserves every prompt before starting work, then `run_reserved_batch()` in `src/fleet_rlm/rlm/recursive_batch.py` runs them on a `ThreadPoolExecutor` capped at `max_parallel_children`. It captures the submitter's `ContextVar` state (so MLflow turn spans propagate), waits with `FIRST_EXCEPTION` and a deadline-aware timeout, cancels queued work on failure, and retains still-running futures via `on_retain_running` because Python threads cannot be force-cancelled. Results preserve input order; any failure is one `RecursiveBatchError` ("recursive child batch failed").
5. **Cleanup gates Root commit.** `_finalize_call()` always attempts `lease.close()`; a failed close is stored as the fatal cleanup error. `raise_if_cleanup_failed()` runs after the Root prediction and refuses success when cleanup failed or pending. `wait_owned()` blocks off the event loop (up to `_PENDING_BATCH_WAIT_TIMEOUT_S = 60s`) for detached batch workers before the runner releases Run resources, so a sibling that outlives its batch cannot orphan a lease.
6. **Evidence return.** Only the child's bounded `answer` text reaches Root, plus structural `Status("recursive", ...)` progress and metrics. Child prompts, answers, reasoning, code, and provider responses never enter public Runtime Events; Root remains the sole authority that issues `SUBMIT`.

### Configuration limits

`RecursiveRLMOptions` defaults and the committed `[profiles.daytona-recursive.rlm]` policy (per `docs/how-to-guides/dspy-integration.md`) line up as: `recursion_enabled = true`, 4 reserved child calls per Turn, 50,000 delegated prompt characters, 8 child iterations (`child_max_iters`), 12 child LM calls, 4,000 child output characters, and at most 2 concurrent child workers. `[defaults.rlm] recursion_enabled = false`, so the normal `daytona` profile exposes neither tool nor recursion instruction; the runner only adds the recursive tools and instruction fragment when `context.delegation.recursive_options.enabled` is true.

## Integration points

- The runner installs the tools and passes the shared `DelegationMetrics`; see [RLM runtime](systems--rlm-runtime) and [Events and tools](systems--rlm-runtime--events-and-tools).
- Child runtimes on Daytona get a dedicated sandbox with a sibling Volume scope `recursive/<workspace>/<run>/<call-index>` and no Fleet capabilities; see [Daytona runtime](systems--daytona-runtime).
- The provider probe exercises one real recursive call at startup; see [DSPy contract](systems--rlm-runtime--dspy-contract).
- Routing evaluation measures whether the model chooses this lane appropriately; see [Routing evaluation](features--routing-evaluation).

## Entry points for modification

- Change budgets or parallelism: `RecursiveRLMOptions` in `src/fleet_rlm/rlm/recursive_calls.py` and the `[*.rlm]` TOML keys (`max_parallel_children > 8` is rejected in code).
- Change batching semantics (ordering, all-or-nothing, retention): `src/fleet_rlm/rlm/recursive_batch.py`.
- Change depth policy: `RLM_NATIVE_CHILD_DEPTH` is deliberately a constant, not a knob; a change is a product decision touching the signature, instructions, docs, and the depth-fallback lane together.
- Add a new child runtime provider: implement `ChildRuntimeLease` / `ChildRuntimeFactory` from `src/fleet_rlm/rlm/child_runtime.py`; the executor itself stays provider-neutral.

## Key source files

| File | Why it matters |
|---|---|
| `src/fleet_rlm/rlm/recursive_calls.py` | Executor, reservation logic, depth fallback, cleanup gating |
| `src/fleet_rlm/rlm/recursive_batch.py` | Bounded concurrent scheduling with retention of running workers |
| `src/fleet_rlm/rlm/child_runtime.py` | Provider-neutral lease protocol and typed errors |
| `src/fleet_rlm/rlm/model_bundle.py` | Copied child LM runtimes with deadline inheritance |
| `docs/how-to-guides/dspy-integration.md` | Recursive harness limits and delegation lane guidance |
