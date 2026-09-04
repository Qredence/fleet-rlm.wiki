# Preparation
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`DefaultRunPreparer` in `src/fleet_rlm/chat/preparation.py` converts one
`ClaimedRun` into one immutable `PreparedTurn` before streaming begins. It
owns cancellation checks, provider environment acquisition, Attachment
staging, capability preparation, bounded Session context, and reverse-order
resource cleanup.

## Directory layout

```text
src/fleet_rlm/chat/
├── preparation.py            # DefaultRunPreparer, PreparedTurn, resources
├── capability_preparation.py # PreparedCapabilities and host tool assembly
├── session_context.py        # bounded Session context manifest
├── run_authority.py          # local effect fence
└── turn_detail_policy.py     # durable output contract consumed later

src/fleet_rlm/runtime/daytona/
└── run_environment.py        # live Daytona RunEnvironment provider
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `DefaultRunPreparer` | `src/fleet_rlm/chat/preparation.py` | Ordered preparation implementation. |
| `PreparedTurn` | `src/fleet_rlm/chat/preparation.py` | Frozen execution context, sinks, and owned cleanup boundary. |
| `RunEnvironment` | `src/fleet_rlm/chat/preparation.py` | Interpreter, sinks, provider release, child factory, and memory hooks. |
| `_PreparedTurnResources` | `src/fleet_rlm/chat/preparation.py` | Idempotent reverse-order cleanup. |
| `PreparedCapabilities` | `src/fleet_rlm/rlm/runtime.py` | Prepared host tools, notices, and workspace capability view. |
| `prepare_host_capabilities()` | `src/fleet_rlm/chat/capability_preparation.py` | Skills, history, attachments, memory, and tool preparation. |
| `build_session_context_manifest()` | `src/fleet_rlm/chat/session_context.py` | Bounded recent-history projection. |

## How it works

`DefaultRunPreparer.prepare()` follows this order:

1. Check Run cancellation and fail with a safe preparation error if the status
   cannot be read.
2. Ask `RunEnvironmentProvider.acquire()` for the interpreter, Attachment and
   Artifact sinks, result-snapshot sink, child factory, and release callbacks.
3. Stage declared Attachments into the Run-private area and retain checksums.
4. Prepare capabilities under the absolute deadline. This builds the
   Session-history view, exact Skill selections, workspace tools, URL tools,
   Attachment tools, memory digest, and `RLMExecutionSpec`.
5. Recheck cancellation and deadline, then build an Attachment context capsule
   when the provider exposes a context mount.
6. Construct `RLMExecutionContext`, retain the acquired callbacks, and return
   `PreparedTurn`.

Any failure after acquisition rolls back in reverse order. `_PreparedTurnResources`
retries incomplete cleanup and publishes the closed boundary only after every
cleanup succeeds. `PreparedTurn.aclose()` also waits for owned post-commit
Memory promotion before releasing its resources.

```mermaid
graph TD
    Claim["ClaimedRun"] --> Check["cancellation and deadline"]
    Check --> Env["RunEnvironmentProvider.acquire"]
    Env --> Attach["stage Attachments"]
    Attach --> Caps["prepare_host_capabilities"]
    Caps --> Context["RLMExecutionContext + RLMExecutionSpec"]
    Context --> Prepared["PreparedTurn"]
    Env -. failure .-> Rollback["reverse-order cleanup"]
    Attach -. failure .-> Rollback
    Caps -. failure .-> Rollback
```

The Session context contains at most six recent previews of 320 characters.
Full committed history remains behind the prepared `read_session_history`
tool. Workspace Memory injection is defensively bounded to 4 KiB and is
dropped rather than allowed to fail a Run when the digest is oversized.

## Integration points

- The live environment provider is in
  `src/fleet_rlm/runtime/daytona/run_environment.py`; see
  [Daytona runtime](systems--daytona-runtime).
- `RLMRunner` consumes `PreparedTurn.execution`; see
  [RLM runtime](systems--rlm-runtime).
- Skills and host tools are described in
  [Skills](systems--skills), [Attachments](systems--attachments), and
  [Workspace file tools](systems--files-workspace).

## Entry points for modification

- Add an acquired resource to `RunEnvironment`, preparation order, and the
  reverse cleanup tuple in `preparation.py`.
- Add a host capability in `capability_preparation.py` with a matching public
  event view.
- Change history bounds in `session_context.py`.
- Change cancellation or claim-loss handoff in `turn_runtime.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/preparation.py` | Preparation order and resource ownership |
| `src/fleet_rlm/chat/capability_preparation.py` | Host capability and tool assembly |
| `src/fleet_rlm/chat/session_context.py` | Bounded Session context |
| `src/fleet_rlm/runtime/daytona/run_environment.py` | Daytona environment composition |
| `src/fleet_rlm/rlm/runtime.py` | Execution context/spec contracts |
