# Interpreter and broker
Active contributors: Zachary BENSALEM

## Purpose

This page covers how one Turn's Python execution actually runs. `DaytonaCodeInterpreter` is the `dspy.RLM`-compatible `execute()` surface. Live execution happens in a persistent namespace owned by an in-sandbox HTTP broker, and host tools are mediated through a poll/fulfill loop over the Daytona preview proxy. The page also covers public output projection (`RLMOutput` deltas), bounded corrective feedback, the no-progress stop, and the synchronous bridge that connects DSPy's worker thread to async sandbox objects.

## Directory layout

```
src/fleet_rlm/daytona/interpreter.py          # DaytonaCodeInterpreter, InProcessInterpreterBackend, _SandboxProcessBackend
src/fleet_rlm/daytona/interpreter_output.py   # _PublicStdoutProjector, output deltas, step-stream closure, _RepairFeedback
src/fleet_rlm/daytona/http_broker.py          # DaytonaHttpToolBroker: start, register tools, poll, fulfill, stop
src/fleet_rlm/daytona/broker_source.py        # BROKER_SERVER_CODE, SUBMIT source, FINAL_OUTPUT_MARKER, TOOL_WRAPPER_TEMPLATE
src/fleet_rlm/daytona/dspy_sync_bridge.py     # _SyncCodeInterpreter, _SyncProcess, _SyncFileSystem, sync_sandbox
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | `CodeInterpreter`-compatible adapter with host-tool and SUBMIT mediation |
| `InProcessInterpreterBackend` | `src/fleet_rlm/daytona/interpreter.py` | Shared-namespace offline backend for deterministic tests and probes |
| `_SandboxProcessBackend` | `src/fleet_rlm/daytona/interpreter.py` | Live sandbox handle whose namespace is owned by the co-located broker |
| `DaytonaHttpToolBroker` | `src/fleet_rlm/daytona/http_broker.py` | Start, register, poll, and fulfill host-tool calls against one sandbox |
| `BROKER_SERVER_CODE` | `src/fleet_rlm/daytona/broker_source.py` | Stdlib-only HTTPServer program uploaded into the sandbox |
| `_PublicStdoutProjector` | `src/fleet_rlm/daytona/interpreter_output.py` | Streams public stdout while hiding the private SUBMIT marker frame |
| `_RepairFeedback` | `src/fleet_rlm/daytona/interpreter_output.py` | Private corrective feedback that never leaks into public frames |
| `_DSPySyncSandboxView` | `src/fleet_rlm/daytona/dspy_sync_bridge.py` | The allowlisted synchronous view used only by DSPy worker execution |

## How it works

DSPy 3.3.x calls `interpreter.execute(code, variables)` synchronously on a worker thread. `DaytonaCodeInterpreter` normalizes the code, binds host tools and SUBMIT support once, and executes through the broker when the backend is a live sandbox. Each call is one iteration of the RLM loop, and the broker keeps one persistent `_namespace`, so Python state survives across iterations within a Run. A later Run gets a fresh sandbox and a fresh namespace.

Host-tool calls inside the sandbox POST to `http://localhost:3000/tool_call` through generated wrappers. The broker records the request, the host polls `/pending` while the execution thread runs, fulfills tools in a `ThreadPoolExecutor` on the host, and POSTs results back to `/result`. The broker server prints the SUBMIT payload as a base64 frame delimited by `__FLEET_FINAL_OUTPUT__`; the projector strips that private frame from the public stream and `_finalize` wraps the parsed payload into the final output.

```mermaid
graph LR
    DSPY[dspy.RLM worker thread] --> SYNC[sync_sandbox view]
    SYNC --> BRIDGE[_SyncBridgeLoop<br/>posts coroutines to service loop]
    BRIDGE --> EXEC[DaytonaCodeInterpreter.execute]
    EXEC --> BROKER[DaytonaHttpToolBroker]
    BROKER --> PROXY[Daytona preview proxy]
    PROXY --> SERVER[broker server in sandbox<br/>fleet_rlm_broker_server.py]
    SERVER --> NS[persistent namespace<br/>Python state across iterations]
    SERVER --> POLL[host poll /pending]
    POLL --> FULFILL[fulfill tools on host<br/>ThreadPoolExecutor]
    FULFILL --> RESULT[POST /result]
    RESULT --> SERVER
    SERVER --> SUBMIT[SUBMIT marker frame]
    SUBMIT --> FINAL[wrap_final_output]
    EXEC --> DELTA[RLMOutput deltas to observer]
```

## Corrective feedback and no-progress stop

Recoverable mistakes return bounded repair messages instead of stopping the Turn. Empty or oversized code (over `DEFAULT_INTERMEDIATE_CODE_CHARS`, 12 000 chars) returns a direct repair. A runtime error becomes `[Error] ...` feedback with an optional truncated `stderr` tail, categorized as `empty_code`, `code_too_large`, `no_progress`, or a bounded error name. `_RepairFeedback` is a private `str` subclass: the public stream projects only the generic "Execution error" label for it.

No-progress detection tracks `(normalized_code, str(result))` per execution. A repeated identical action that produces no progress returns one bounded repair; a second consecutive identical repeat raises `RunNoProgressError` and terminates the Turn. Any different action resets the counter, and a final output clears it.

## Public output projection

`src/fleet_rlm/daytona/interpreter_output.py` owns how one step's `RLMOutput` stream is projected. `_emit_output_delta` forwards stdout as capped, per-step deltas (observation bound 10 000 chars). `_flush_step_output` closes the stream idempotently without repeating already-streamed content, and distinct terminal texts (the final label, repair feedback) replace the stream with one canonical non-delta frame. Stream closure blocks straggler stdout from late backend callbacks. These events feed the `ObservationObserver` and reach the TUI over SSE.

## The synchronous bridge

`src/fleet_rlm/daytona/dspy_sync_bridge.py` provides `_SyncCodeInterpreter` (`create_context`, `run_code`, `delete_context`), `_SyncProcess` (`code_run`, process sessions), and `_SyncFileSystem`. `sync_sandbox(sandbox, loop)` builds the view, and every method posts the SDK coroutine to the registered composition-wide bridge service loop, then blocks with a 0.5 s poll. The bridge owns no threads, so Turns cannot leak daemon threads; `tombstone_sync_sandbox` makes post-release calls fail typed-fast. It is an allowlisted transport only, not a synchronous Daytona client stack, and the service loop never performs nested synchronous waits.

## Integration points

- `src/fleet_rlm/daytona/run_environment.py` builds the lease interpreter through `_build_interpreter` in `src/fleet_rlm/daytona/session_manager.py` and passes it into the `RunEnvironment` consumed by the RLM runner.
- `bind_observer` wires `ObservationObserver` to the interpreter; `bind_context_capsule` binds the attachment context manifest before the RLM starts.
- `src/fleet_rlm/daytona/recursive_child_runtime.py` reuses `DaytonaCodeInterpreter` for child RLMs, each with its own sandbox lease.
- `src/fleet_rlm/rlm/errors.py` defines `RunNoProgressError` and `RunTerminalError`; the interpreter raises them after the repair budget.

## Entry points for modification

- Change execution caps and timeouts in `src/fleet_rlm/daytona/interpreter.py` (output cap 4 000 chars, timeout 120 s) or through `rlm_max_execution_output_chars` / `rlm_execution_timeout_s` in `config/fleet.toml`.
- Change broker behavior in `src/fleet_rlm/daytona/http_broker.py` and the generated server in `src/fleet_rlm/daytona/broker_source.py`.
- Change output projection in `src/fleet_rlm/daytona/interpreter_output.py`.
- Change the sync bridge routing or guards in `src/fleet_rlm/daytona/dspy_sync_bridge.py`.

## Key source files

| File | What it owns |
| --- | --- |
| `src/fleet_rlm/daytona/interpreter.py` | `DaytonaCodeInterpreter`, backends, binding, repair and no-progress policy |
| `src/fleet_rlm/daytona/interpreter_output.py` | Public stdout projection, step-stream closure, repair-feedback privacy |
| `src/fleet_rlm/daytona/http_broker.py` | Broker startup, tool registration, poll/fulfill loop, health, stop |
| `src/fleet_rlm/daytona/broker_source.py` | Broker server source, SUBMIT generation, final-payload extraction |
| `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Sync views and the composition-wide bridge service loop |

See [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases) for how the interpreter gets its lease, [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace) for the files host tools touch, and the [Workspace files feature](features--workspace-files) and [Workspace memory feature](features--workspace-memory) pages for the tool surfaces the broker mediates.
