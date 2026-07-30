# Interpreter and broker

Every Daytona Run executes through a fresh `DaytonaCodeInterpreter` that adapts DSPy's synchronous `CodeInterpreter` contract to the async Daytona Sandbox. Host tools and the `SUBMIT` final-output protocol are mediated inside the Sandbox by a small threaded HTTP server, the `DaytonaHttpToolBroker`, that the host polls through the Sandbox preview link.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | DSPy-facing interpreter: `execute(code, variables)`, `shutdown()`, observer binding, output caps |
| `_SandboxCodeInterpreterBackend` | `src/fleet_rlm/daytona/interpreter.py` | Stateful REPL adapter over `sandbox.code_interpreter.run_code` with a persistent context |
| `InProcessInterpreterBackend` | `src/fleet_rlm/daytona/interpreter.py` | Shared-namespace offline backend used by credential-free tests |
| `BackendExecutionResult` | `src/fleet_rlm/daytona/interpreter.py` | Normalized `(stdout, final, error, stderr, error_category)` outcome |
| `_RepairFeedback` | `src/fleet_rlm/daytona/interpreter.py` | Error text returned to the RLM loop for repair but projected publicly only as "Execution error" |
| `_SyncDaytonaSandbox` / `sync_sandbox()` | `src/fleet_rlm/daytona/interpreter.py` | The single allowlisted async-to-sync bridge (`asyncio.run_coroutine_threadsafe`) for the DSPy worker thread |
| `DaytonaHttpToolBroker` | `src/fleet_rlm/daytona/http_broker.py` | Uploads and starts the in-sandbox server, injects tool wrappers, polls `/pending`, fulfills via `tool_executor` |
| `FleetFinalOutputError` | `src/fleet_rlm/daytona/http_broker.py` | Raised inside the Sandbox when `SUBMIT` completes; carries the final payload |
| `build_submit_setup_code` / `extract_final_payload` | `src/fleet_rlm/daytona/http_broker.py` | Generates the typed or generic `SUBMIT` source and parses the `__FLEET_FINAL_OUTPUT__` marker from stdout |

## How a Turn executes

The interpreter deliberately uses `sandbox.code_interpreter.run_code` (stateful REPL context), not `process.code_run` (stateless). The lease owns one context; `close()` deletes only that context, never the Sandbox.

```mermaid
sequenceDiagram
    participant R as dspy.RLM
    participant I as DaytonaCodeInterpreter
    participant K as DaytonaHttpToolBroker
    participant S as Sandbox interpreter
    participant H as Host tools

    R->>I: execute(code)
    I->>K: ensure tool bindings injected
    I->>S: run_code(code) [worker thread via sync bridge]
    par sandbox calls host tool
        S->>K: POST /tool_call (localhost:3000)
        K->>H: poll GET /pending via preview link
        H-->>K: POST /result
        K-->>S: tool result
    end
    S-->>I: stdout / error / final marker
    I-->>R: truncated output, _RepairFeedback, or wrapped FinalOutput
```

Behavior highlights in `src/fleet_rlm/daytona/interpreter.py`:

- Code is normalized and bounded: empty code and code over `max_code_chars` (default 12,000) return `_RepairFeedback` instead of executing. Stdout is truncated head-and-tail to `execution_output_cap` (default 4,000).
- User-generated Python errors are part of the RLM feedback loop: they come back as `_RepairFeedback` with a bounded category (only a small allowlist of exception names retains its name; everything else is `execution_error`), plus an f-string hint for the known backslash SyntaxError. Provider and transport failures still raise through `map_provider_error()`.
- SUBMIT detection works in both backends: in-process via the raised `FleetFinalOutputError`, and in the Sandbox via `extract_final_payload()` scanning stdout for the `__FLEET_FINAL_OUTPUT__` marker. A successful final payload is wrapped by `wrap_final_output()` from `src/fleet_rlm/rlm/dspy_interpreter_contract.py`.
- Repeating the exact same `(code, result)` pair raises `TurnNoProgressError`, which stops the loop instead of burning iterations.
- Live evidence streams through an `ObservationObserver`: `StepStarted`, bounded `RLMCode`, `RLMOutput`, and `StepFinished` per execution. `llm_query` and `llm_query_batched` get explicit `ToolEventView` projections that expose only prompt counts and character totals. Everything rides a `turn_phase_span("sandbox.execute")` for fail-soft MLflow tracing.
- `sync_sandbox()` refuses to run on its owning event loop (`InterpreterThreadError`), so the sync bridge can only execute on the DSPy worker thread.

## HTTP tool broker

The broker in `src/fleet_rlm/daytona/http_broker.py` exists because Sandboxes cannot receive inbound connections from the Fleet host directly. `ensure_started()` uploads a stdlib-only `fleet_rlm_broker_server.py` to `/home/daytona/`, verifies its sha256 before launch (`BrokerIntegrityError` on mismatch), starts it as a Daytona process session, resolves the preview link for port 3000 with bounded retries on transient 5xx, and waits on `/health` (auth rejections fail fast as `BrokerHealthAuthError`).

Protocol details:

- The server is a `ThreadingMixIn` HTTPServer. `POST /tool_call` from injected wrappers blocks up to 180 seconds waiting for a host result. The host polls `GET /pending?max=8` every 50 ms; each pending call carries a single-use `lease_token` so `/result` rejects stale claims with 409.
- All mutating routes require an `X-Broker-Secret` compared with `hmac.compare_digest`; the secret is a per-broker `secrets.token_urlsafe(32)`. The host adds `X-Daytona-Preview-Token` when the preview link provides one.
- `register_tools()` only accepts valid Python identifier names and generates one wrapper per tool from its `inspect.signature`; positional-only parameters travel in `args`, keyword-capable ones in `kwargs`. Wrappers call `http://localhost:3000/tool_call` with urllib inside the Sandbox.
- `execute_with_callbacks()` runs `run_code` on a daemon thread while the host thread polls; a `ThreadPoolExecutor` fulfills up to 8 pending calls per tick. One pooled `httpx.Client` serves the whole broker lifetime, because per-request connections paid a TLS handshake to the preview proxy on every 50 ms poll. Per-execution `poll_count` and `tool_call_count` land in `last_execution_stats` for tracing.
- `stop()` swaps out and closes the client, then deletes the Daytona process session; late in-flight requests fail into suppressed error paths instead of hanging.
- `WorkspaceToolError` from host tools crosses the broker as a structured `{ok: False, error, message}` payload rather than a traceback; every other exception string is sanitized by `sanitize_provider_message()`.

## Integration points

- DSPy construction and usage rules live behind `src/fleet_rlm/rlm/dspy_contract.py`; inject and `FinalOutput` knowledge behind `src/fleet_rlm/rlm/dspy_interpreter_contract.py`. See [RLM runtime](systems--rlm-runtime).
- Turn preparation installs a fresh interpreter per Run through the lease; see [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases) and [Turn pipeline](systems--turn-pipeline).
- Workspace host tools that the broker forwards are defined in `src/fleet_rlm/files/workspace_tools.py`.

## Entry points for modification

- Execution bounds: `DEFAULT_EXECUTION_OUTPUT_CHARS`, `DEFAULT_EXECUTION_TIMEOUT_S`, `DEFAULT_INTERMEDIATE_CODE_CHARS` in `src/fleet_rlm/daytona/interpreter.py` (surfaced as the `rlm_execution_timeout_s` and `rlm_max_execution_output_chars` settings).
- Repair-loop behavior: `_RepairFeedback`, `_repair_category()`, `_reject_repeated_no_progress()`.
- Broker transport: `_BROKER_PORT`, poll interval, `/pending` batch size, and the 180-second `/tool_call` wait in `src/fleet_rlm/daytona/http_broker.py`.
- Offline testing seam: `InProcessInterpreterBackend` implements the same binds/SUBMIT contract without a Sandbox.

## Key source files

| File | What to read first |
| --- | --- |
| `src/fleet_rlm/daytona/interpreter.py` | `DaytonaCodeInterpreter.execute()`, `_finalize()`, `sync_sandbox()` |
| `src/fleet_rlm/daytona/http_broker.py` | `ensure_started()`, `execute_with_callbacks()`, `_BROKER_SERVER_CODE` |
| `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | `wrap_final_output()`, `needs_tool_reinjection()` |
