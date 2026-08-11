# Interpreter and HTTP broker
Active contributors: Zachary BENSALEM

The Daytona interpreter is the execution seam consumed by the native DSPy RLM.
`DaytonaCodeInterpreter` presents a synchronous `execute()` surface while the
Daytona SDK remains asynchronous and loop-affine. In a live Sandbox, generated
Python runs in one persistent broker-owned namespace for the life of one
Interpreter Lease. This keeps variables and imports available across RLM
steps, but never carries state into a later Run.

## Async SDK, synchronous DSPy

FastAPI, provisioning, Workspace I/O, and provider lifecycle stay native
async. DSPy's interpreter port and host Tool callbacks are synchronous, so
`sync_sandbox()` exposes a deliberately small synchronous view:

```mermaid
flowchart LR
    DSPY["DSPy worker thread<br/>sync interpreter port"] --> BR["Sync bridge"]
    BR -->|run_coroutine_threadsafe| LOOP["composition service loop"]
    LOOP --> SDK["async Daytona SDK"]
    SDK --> SB["Sandbox code interpreter / process / fs"]
    LOOP -.->|never blocks synchronously| BR
```

`_SyncDaytonaSandbox` wraps only the allowed `code_interpreter`, `process`,
`fs`, and preview-link operations. Calls post coroutines to the composition
loop and block the worker thread until they settle. The bridge rejects calls
from its owning event loop, rejects a closed/stopped loop, and has bounded
polling so an unhealthy loop fails with a typed `DaytonaAdapterError` rather
than hanging. `set_bridge_service_loop()` is installed by Daytona composition
and cleared after provider resources are disposed.

This boundary is why application code must not construct SDK clients in routes
or call Daytona from arbitrary threads. Private deterministic tests use
`InProcessInterpreterBackend` and keyword-only test doubles instead of the
bridge.

## Persistent namespace and final output

`DaytonaCodeInterpreter` enforces bounded code and output sizes, emits
StepStarted/Code/Output/Finished observations, and turns execution failures
into bounded repair feedback. Repeating the same code and result raises a
no-progress terminal error. Standard output is captured with a 64 KiB internal
cap and projected through the configured public observation cap.

Before the first execution the interpreter binds:

- run-local host Tools;
- the typed or generic `SUBMIT` function;
- the private final-output marker/envelope;
- an optional integrity-bound Attachment context capsule.

`SUBMIT(...)` serializes a JSON object, emits a private marker frame, and raises
the internal `FleetFinalOutputError`. The host extracts that payload and wraps
it as DSPy final output. The marker is an implementation detail, not a public
Runtime Event and not durable Turn schema.

## Daytona HTTP broker

Live Sandboxes cannot directly call host Python functions. The broker solves
that channel without opening a general host socket:

1. Fleet generates the broker server source and uploads it to
   `/home/daytona/fleet_rlm_broker_server.py`.
2. `ensure_started()` hashes the uploaded file inside the Sandbox and refuses
   to continue if the digest differs.
3. A process session launches the broker on port `3000`; Fleet obtains a
   Daytona preview link and waits for `/health`.
4. Host Tool wrappers are injected into the persistent namespace. A wrapper
   POSTs a request to `localhost:3000/tool_call` with a per-broker secret.
5. The host polls `/pending`, claims each request with a lease token, runs the
   allowlisted host callable, and POSTs `/result`.
6. The Sandbox wrapper resumes and returns the result or a sanitized error.

The preview proxy uses the broker secret and Daytona preview token. Preview
link lookup retries only transient network/timeout/5xx failures. Health
authentication failures fail fast. Requests and outputs are bounded
(`2 MiB` request bytes and `64 KiB` broker output), broker polling is pooled
for up to eight host Tool callbacks, and stale result claims are rejected.

```mermaid
sequenceDiagram
    participant PY as Sandbox Python namespace
    participant HTTP as localhost broker
    participant POLL as Fleet host poller
    participant TOOL as host Tool

    PY->>HTTP: POST /tool_call
    HTTP-->>PY: waits for result
    POLL->>HTTP: GET /pending
    HTTP-->>POLL: claim + lease token
    POLL->>TOOL: execute allowlisted callable
    TOOL-->>POLL: bounded result or safe error
    POLL->>HTTP: POST /result
    HTTP-->>PY: result / error
```

The broker is a mediation channel, not JSON-RPC and not a second durable
runtime. Its process session and HTTP client are stopped during interpreter
shutdown. Strict cleanup is used for recursive-child close; normal Run cleanup
suppresses cleanup noise after preserving the primary execution outcome.

## Host Tools and observations

The host owns Tool registration and event views. Tool functions are not
arbitrary values supplied by the request. The broker forwards named keyword
arguments, catches host exceptions, and sanitizes messages. Workspace Tool
failures become structured `{ok: false, error, message}` values where the
public host contract permits; provider and interpreter errors remain closed
categories.

Live observations are collected at the interpreter boundary, not reconstructed
from provider logs. The observer receives bounded code, output deltas,
execution status, and timing. `RLMRunner` later reconciles these observations
with the completed native DSPy trajectory to fill gaps without duplicating
already streamed evidence. Public SSE projection remains in
`src/fleet_rlm/api/sse.py`.

## Context capsule integrity

Attachments are not interpolated into generated code. Preparation creates an
authorized manifest under the mounted scope and binds its mount root plus
SHA-256 to the interpreter/broker before startup. The broker verifies the
manifest digest, canonical mount root, each Attachment path, byte size, and
checksum before exposing `context`. Any integrity failure is mapped to
`ContextIntegrityError`; raw paths and provider details do not cross the API.

## Source and test map

| Abstraction | Full repository-root source path | Focused evidence |
| --- | --- | --- |
| Interpreter lifecycle, output, bridge, and execution bounds | `src/fleet_rlm/daytona/interpreter.py` | `tests/unit/backend/test_daytona_adapter.py` |
| Broker server source, `SUBMIT`, envelope extraction | `src/fleet_rlm/daytona/broker_source.py` | `tests/unit/backend/test_daytona_adapter.py` |
| Host-side preview broker, polling, Tool fulfillment, cleanup | `src/fleet_rlm/daytona/http_broker.py` | `tests/live/backend/test_phase1_daytona_stream.py` |
| Public observation projection | `src/fleet_rlm/daytona/interpreter_output.py` | `tests/unit/backend/test_phase1_daytona_stream_cleanup.py` |
| Context capsule and RLM integration | `src/fleet_rlm/daytona/run_environment.py` and `src/fleet_rlm/rlm/runner.py` | `tests/live/backend/test_fleet_rlm_daytona_mvp.py` |

The deterministic private composition bypasses the HTTP broker entirely:
`InProcessInterpreterBackend` binds host callables directly in a local
namespace. That is a credential-free test seam, not evidence that production
Daytona can call host functions in-process.
