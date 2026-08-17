# Interpreter and broker

Active contributors: Zachary BENSALEM

## Purpose

DSPy's interpreter port is synchronous; Fleet's Daytona SDK objects are async and loop-affine. Three files resolve that mismatch. `src/fleet_rlm/daytona/dspy_sync_bridge.py` gives the DSPy worker thread an explicit sync view that posts SDK coroutines onto the composition loop. `src/fleet_rlm/daytona/interpreter.py` adapts a Daytona Sandbox into the `dspy.RLM` code interpreter with bounded, corrective feedback. `src/fleet_rlm/daytona/broker_source.py` and `src/fleet_rlm/daytona/http_broker.py` mediate host-tool calls and the `SUBMIT` protocol between generated code inside the Sandbox and host callables on the Fleet host.

## Directory layout

```
src/fleet_rlm/daytona/
├── dspy_sync_bridge.py    # SyncBridgeDispatcher, sync_sandbox, tombstone_sync_sandbox
├── interpreter.py         # DaytonaCodeInterpreter, InProcessInterpreterBackend, sandbox_backend
├── interpreter_output.py  # stdout delta projection, stream closure, _RepairFeedback
├── broker_source.py       # BROKER_SERVER_CODE, SUBMIT source, FINAL_OUTPUT_MARKER parsing
├── http_broker.py         # DaytonaHttpToolBroker poll/fulfill transport
└── errors.py              # sanitize_provider_message, map_provider_error
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `SyncBridgeDispatcher` | `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Per-composition registration of the servicing event loop (P20/QRE-154) |
| `sync_sandbox` / `tombstone_sync_sandbox` | `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Build / invalidate the DSPy-only sync sandbox view |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | CodeInterpreter-compatible adapter with host-tool and SUBMIT mediation |
| `InProcessInterpreterBackend` | `src/fleet_rlm/daytona/interpreter.py` | Shared-namespace offline backend for tests |
| `_SandboxProcessBackend` | `src/fleet_rlm/daytona/interpreter.py` | Live sandbox handle; real execution always runs via the broker |
| `sandbox_backend` | `src/fleet_rlm/daytona/interpreter.py` | Build the stateful backend (optionally through the sync bridge) |
| `BackendExecutionResult` | `src/fleet_rlm/daytona/interpreter.py` | Normalized stdout/final/error/context-access outcome |
| `_RepairFeedback` | `src/fleet_rlm/daytona/interpreter_output.py` | Private corrective feedback returned to RLM, never projected publicly |
| `_PublicStdoutProjector` | `src/fleet_rlm/daytona/interpreter_output.py` | Hides the private SUBMIT stdout frame from public output |
| `BROKER_SERVER_CODE` | `src/fleet_rlm/daytona/broker_source.py` | Stdlib-only HTTP server source run inside the Sandbox |
| `extract_final_payload` / `final_output_frame` | `src/fleet_rlm/daytona/broker_source.py` | Parse / render the marker-bracketed final payload |
| `DaytonaHttpToolBroker` | `src/fleet_rlm/daytona/http_broker.py` | Transport: ensure_started, execute_code, execute_with_callbacks, stop |
| `FleetFinalOutputError` | `src/fleet_rlm/daytona/http_broker.py` | Raised inside the interpreter when SUBMIT completes |

## How it works

```mermaid
graph TD
    RLM["dspy.RLM (host worker thread)"] --> INTP["DaytonaCodeInterpreter.execute"]
    INTP --> NORM{"empty / oversized code?"}
    NORM -->|repair| RF["_RepairFeedback (private)"]
    NORM -->|ok| BIND["_ensure_bindings: tools + SUBMIT"]
    BIND --> BROKER["DaytonaHttpToolBroker"]
    INTP --> BRIDGE["sync_sandbox view"]
    BRIDGE -->|run_coroutine_threadsafe| LOOP["composition event loop"]
    LOOP --> SDK["AsyncSandbox fs/process"]
    BROKER -->|POST /execute via preview URL| SBROKER["in-sandbox broker server"]
    SBROKER -->|pending tool calls| POLL["host _poll_once / _fulfill"]
    POLL --> TOOLS["host dspy.Tools (kwargs-only)"]
    SBROKER --> SUBMIT["FleetFinalOutputError final payload"]
    INTP --> OUT["interpreter_output projection"]
    OUT --> SSE["RLMOutput events / SSE"]
```

### Sync bridge (P20)

Daytona SDK objects fail with "attached to a different loop" anywhere except the loop that created them. The composition registers that loop on its `SyncBridgeDispatcher`; `sync_sandbox(sandbox, loop, dispatcher)` wraps `code_interpreter`, `process`, and `fs` in sync facades that post each awaitable via `asyncio.run_coroutine_threadsafe` and block on the result. Two guards keep the bridge safe:

- A bridge call made on the owning loop itself raises `InterpreterThreadError` instead of deadlocking — registered loops never perform nested synchronous waits (the RC-7 property), so posted coroutines are always serviced.
- `tombstone_sync_sandbox()` invalidates the view at lease release so late calls fail typed-fast instead of posting onto a loop that may be servicing another Run.

Dispatcher resolution order pins authority at view creation: injected composition dispatcher, then legacy process-default dispatcher, then the caller-captured loop (test fallback). One dispatcher is composition state and must never be tombstoned per view.

### Interpreter execution

`DaytonaCodeInterpreter.execute()` enforces bounded, recoverable behavior. Empty code and code over `DEFAULT_INTERMEDIATE_CODE_CHARS` (12 000) return a direct `_RepairFeedback` message instead of executing. A repeated identical (code, output) pair returns one bounded no-progress repair; a second consecutive identical repeat raises `RunNoProgressError` and terminates the Turn. Executed output is truncated head-tail to `DEFAULT_EXECUTION_OUTPUT_CHARS` (4 000), and every step emits `StepStarted` / `RLMCode` / `RLMOutput` deltas / `StepFinished` through the bound observer. A built-in repair hint is appended for the known f-string backslash SyntaxError so the model can self-correct.

### Broker transport

On first tool use against a live Sandbox, `_ensure_bindings()` constructs a `DaytonaHttpToolBroker`: it uploads `BROKER_SERVER_CODE` (a stdlib `http.server` with one locked persistent namespace), verifies a SHA-256 of the uploaded asset, starts it in a named Sandbox session, resolves the Daytona preview URL (with retry), and waits on `/health`. The host then:

- registers tool wrappers (kwargs-only, mirroring DSPy 3.3.x interpreter tool signatures),
- injects the `SUBMIT`/`FleetFinalOutputError` setup code, including a typed SUBMIT signature when output fields are declared,
- posts generated code to `/execute` with a request cap of 2 MiB and output cap of 64 KiB,
- polls `/pending` at 50 ms and fulfills host tools on a small thread pool with copied Turn/MLflow contexts, posting results back to `/result`,
- streams stdout incrementally through `/output` polling keyed by an execution id.

`SUBMIT` prints a marker-bracketed base64 JSON frame (`__FLEET_FINAL_OUTPUT__`) and raises `FleetFinalOutputError`; the host extracts the payload via `extract_final_payload`. The broker is hardened with a per-Sandbox `secrets.token_urlsafe(32)` secret header and the preview token; every failure string is routed through `sanitize_provider_message` in `src/fleet_rlm/daytona/errors.py`, which strips credentials and private paths.

## Integration points

- `src/fleet_rlm/rlm/runner.py` binds the observer and drives `await rlm.acall(interpreter, ...)`; see [Interpreter contract](systems--rlm-runtime--interpreter-contract) and [Turn pipeline](systems--turn-pipeline).
- Host tools arrive as typed `dspy.Tool` objects from `src/fleet_rlm/rlm/context.py` (`RLMExecutionSpec`); `llm_query`/`llm_query_batched` get dedicated bounded tool-event views.
- Context capsules: `bind_context_capsule()` pins a manifest SHA-256 into the broker so the injection seam `_fleet_load_context_manifest` verifies mount root and per-entry checksums inside the Sandbox before generated code can read prepared attachments; see [Attachments](features--attachments).
- `MemoryOutboxReconciler` and the optimization lanes reuse `sync_sandbox` for their own worker-thread file access; see [Workspace agent](systems--daytona-runtime--workspace-agent).

## Entry points for modification

- Output and feedback bounds: `DEFAULT_EXECUTION_OUTPUT_CHARS`, `DEFAULT_EXECUTION_TIMEOUT_S`, `DEFAULT_INTERMEDIATE_CODE_CHARS` in `src/fleet_rlm/daytona/interpreter.py`.
- Broker wire constants (port, request/output caps): `DEFAULT_BROKER_PORT`, `_MAX_EXECUTE_REQUEST_BYTES`, `_MAX_EXECUTE_OUTPUT_CHARS` in `src/fleet_rlm/daytona/http_broker.py`; update `BROKER_SERVER_CODE` placeholders in `src/fleet_rlm/daytona/broker_source.py` together.
- Public stream behavior (deltas, closing flush): `src/fleet_rlm/daytona/interpreter_output.py`.
- Error classification surface: `ProviderFailureKind` and `classify_provider_error` in `src/fleet_rlm/daytona/errors.py`.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Sync view over async sandbox SDK objects |
| `src/fleet_rlm/daytona/interpreter.py` | DSPy-facing interpreter with corrective feedback |
| `src/fleet_rlm/daytona/interpreter_output.py` | Public output projection and stream lifecycle |
| `src/fleet_rlm/daytona/broker_source.py` | Pure broker and SUBMIT source generation |
| `src/fleet_rlm/daytona/http_broker.py` | Poll/fulfill transport over the preview proxy |
| `src/fleet_rlm/daytona/errors.py` | Sanitized provider error mapping |

Related: [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases) owns how the Sandbox behind this interpreter is obtained and torn down.
