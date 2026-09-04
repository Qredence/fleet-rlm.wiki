# Complexity hotspots

The table uses raw Python and TypeScript line counts from the 2026-09-04
checkout. Generated files are marked and are not cleanup targets.

## Top files

| Lines | File | What lives in it |
| ---: | --- | --- |
| 2,833 | `src/fleet_rlm/rlm/session_runtime.py` | Session-scoped native RLM reuse, history checkpoints, and runtime rotation |
| 2,791 | `src/fleet_rlm/workspace/storage.py` | Workspace Volume filesystem gateway |
| 2,273 | `src/fleet_rlm/workspace/memory.py` | Workspace Memory lifecycle and persistence coordination |
| 2,228 | `tools/fleet-tui/src/generated/openapi.ts` | Generated HTTP client types; owned by `make api-sync` |
| 2,046 | `src/fleet_rlm/daytona/session_manager.py` | Daytona Session sandbox lifecycle |
| 2,004 | `src/fleet_rlm/daytona/broker.py` | Daytona host-tool broker and bounded polling |
| 1,944 | `src/fleet_rlm/rlm/runtime.py` | Native RLM execution and event projection |
| 1,851 | `src/fleet_rlm/runtime/daytona/run_environment.py` | Live Turn environment composition |
| 1,623 | `src/fleet_rlm/rlm/recursion.py` | Recursive delegation, budgets, batching, and metrics |
| 1,583 | `src/fleet_rlm/rlm/events.py` | Runtime Event vocabulary and event helpers |
| 1,493 | `src/fleet_rlm/chat/turn_runtime.py` | Claim, stream, settlement, and cleanup orchestration |
| 1,160 | `src/fleet_rlm/daytona/workspace_agent/runtime.py` | Standalone Workspace Agent program sent into a Sandbox |

## Why they are large

`session_runtime.py` is large because Session affinity has to keep native
DSPy state, checkpointed History, current-Turn Tools, and compatibility
fingerprints together. `storage.py` and `memory.py` implement the full
Workspace Volume and Memory state machines, including integrity and cleanup
rules. `broker.py` and `session_manager.py` are large because Daytona resource
ownership, retry boundaries, and concurrent Session work must be explicit.

`src/fleet_rlm/daytona/workspace_agent/runtime.py` is a special case. It is
packaged as a standalone program and executed inside Daytona, so it cannot
share host-side imports. Ruff and `ty` exclude that remote program by design.
The generated OpenAPI client is likewise excluded from hand-maintained
cleanup.

## Splitting signals

The current boundaries are meaningful rather than accidental monoliths:

- `src/fleet_rlm/chat/` separates preparation, claims, lifecycle, authority,
  and runtime streaming;
- `src/fleet_rlm/rlm/` separates the DSPy compatibility contract, program
  construction, execution, events, results, recursion, and Session runtime;
- `src/fleet_rlm/daytona/` keeps SDK calls, broker polling, leases, and
  Workspace Agent installation behind one provider boundary.

Any split should preserve these ownership boundaries and the per-Turn
deadline/cleanup guarantees. See [Turn ownership](systems--turn-pipeline--ownership)
and [Daytona runtime](systems--daytona-runtime).
