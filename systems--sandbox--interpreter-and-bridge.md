# Interpreter and bridge

Active contributors: Zachary Bensalem

`DaytonaInterpreter` in `src/fleet_rlm/sandbox/interpreter.py` adapts DSPy's `CodeInterpreter` protocol
to a Fleet sandbox. DSPy sees a synchronous interpreter that executes code and returns a value, a
`FinalOutput`, or a `CodeExecutionError`. Underneath, each interpreter owns one Fleet namespace, one
Daytona `code_interpreter` context, and a small host-tool surface. The bridge between the two sides is
a marker-line protocol defined in `src/fleet_rlm/sandbox/runtime/repl.py` and consumed by
`src/fleet_rlm/sandbox/repl.py`.

## The interpreter object

Construction validates bridged tool names before anything runs. A name must be a string, a Python
identifier, not a keyword, and not reserved. The reserved set is shared with the sandbox runtime:

`__builtins__`, `llm_query`, `llm_query_batched`, `jev_decide_batched`, `SUBMIT`, `list_skills`,
`use_skill`, `read_skill_reference`, `run_skill_script`, `save_skill`.

Each interpreter gets `ns_id = ns_<8 hex chars>`, a copied `contextvars` context, its own host-call
counter and lock, and an observed-figures set used by the SUBMIT guard. `output_fields` stays `None`
until DSPy's RLM sets it before a run; it is then forwarded to the sandbox so `SUBMIT` knows the
signature's output names. `start()` is idempotent, raises if the interpreter was already shut down,
ensures the sandbox, and registers the interpreter with the manager. `shutdown()` drops the remote
namespace context once and shuts down the manager only when the interpreter owns it. A nested code
agent that never returns gives no success attestation, so cleanup does not publish its outputs.

## Host tool dispatch

Every bridged call arrives as a decoded `FLEET_CALL` payload and runs in the interpreter's copied DSPy
context via `answer_host_call`. That context matters: the tool sees the same `dspy.settings` and LM
configuration as the execution that requested it.

Dispatch order:

1. Validate that `args` is a list and `kwargs` is a dict.
2. Look in `_BUILTINS` for `llm_query`, `llm_query_batched`, or `jev_decide_batched`.
3. Otherwise look in the registered `tools` mapping.
4. Anything else raises `KeyError("Unknown bridged tool: ...")`.

Each call emits `tool_start` and one `tool_end` with `ok`, `duration_ms`, and either a bounded output
preview or an `error_type`. Predictor-facade calls (names starting with `__dspy_`) and semantic LM
queries (`llm_query`, `llm_query_batched`) are marked `[predictor payload omitted]` in both events, so
model internals do not leak into the activity stream. A tool exception is returned to the sandbox as
`{"error": str(exc)[:2000]}`, which the runtime raises as `RuntimeError` inside the cell.

| Tool | Validation | Budget |
| --- | --- | --- |
| `llm_query` | Exactly one string prompt, at most 100,000 characters | 1 `generation_query` |
| `llm_query_batched` | 1 to 100 string prompts, each at most 100,000 characters | one per prompt |
| `jev_decide_batched` | `items` list of bounded strings, one question up to 10,000 chars, 1 to 20 unique choices up to 256 chars | one per item, `other_decisions` |

A Flex-registered override named `llm_query` or `llm_query_batched` takes precedence over the builtin.
`llm_query` uses `manager.sub_lm` when configured, with `disable_history=True`, and charges the shared
budget first. Batched queries fan out on a thread pool of at most 8 workers and charge for the whole
batch up front. `jev_decide_batched` builds a `dspy.Predict(item_decision(choices))` batch, uses
`manager.jev_lm` when present, opens a `jev_batch_decisions` span, and applies `decision_usage` so the
decision tokens appear in the streamed usage. Its MLflow callback is removed for the Jev LM because
the manual span already carries the usage.

The `__dspy_call__` and `__dspy_construct__` paths support DSPy's in-REPL facade. Code agents are
tracked in `_code_agent_handles`, and a native code agent's `workspace_manifest` is narrowed to paths
the child will actually have: all `skills/` plus either all `files/` or the selected
`native_input_paths`. Advertising an inaccessible path would make the child's first read fail.

## Execution path

`execute(code, variables=None)` is the only entry DSPy uses.

1. Reject non-string code and code over 1 MB (`1_000_000` bytes), and non-dict variables.
2. Convert variables with `pydantic_core.to_jsonable_python`. Unsupported objects are not stringified,
   because Flex restores its native Type wrappers at facade calls.
3. `start()` the interpreter and classify the run as `bootstrap` when `code == SHIM_SETUP`, otherwise
   `task`.
4. On a task with variables, observe their numbers for the grounding check. Then `check_turn()` and
   emit `repl_code`.
5. Open the `sandbox.exec` span and call `manager.run_namespace(self, payload)`. The payload carries
   `code`, `variables`, the registered tool names, and `outputs` when `output_fields` is set.
6. Map the response and always emit `repl_output` in `finally`.

The `sandbox.exec` span is created manually with `SpanType.TOOL`. It records `phase`, `namespace`,
`execution_id`, `agent_id`, `parent_agent_id`, and `sandbox_id` as attributes; redacted code as input;
bounded `stdout`, `stderr`, `value`, `skill_activity`, `skill_activity_truncated`, and `error` as
outputs; plus `host_calls`, `transport_retries`, and `outcome`. Because the span is manual and short,
overlapping Flex orchestration spans cannot double-count child execution durations.

Response mapping:

| Response | Return |
| --- | --- |
| `error` truthy | `record_sandbox_error()`, outcome `remote_code_error`, raise `CodeExecutionError` with the last 20,000 characters of output |
| `final` present on a task | Run the grounding guard, then `FinalOutput(final)` |
| `has_value` with a non-`None` value | Return the value |
| otherwise | Return trimmed `stdout + stderr`, last 20,000 characters, or `None` |

Transport exceptions are classified for the span and the stream: `transport_uncertain` for
`ExecutionOutcomeUnknownError`, `deadline` for `TimeoutError`, `cancelled` when the root cancellation
flag is set, and `transport_error` otherwise. A guard rejection is recorded as
`ungrounded_submit_rejected`. These are observability labels; the exception itself still propagates.

One execution, including a bridged host call, looks like this:

```mermaid
sequenceDiagram
    participant DSPy
    participant I as DaytonaInterpreter
    participant M as DaytonaSandboxManager
    participant T as repl.run
    participant R as runtime/repl.py
    participant H as Host tool

    DSPy->>I: execute(code, variables)
    I->>M: run_namespace(interpreter, payload)
    M->>T: run(sandbox, context, payload, on_call)
    T->>R: run_code _fleet_exec(payload)
    R->>R: _run captures stdout into BoundedBuffer
    R-->>T: FLEET_CALL line on stdout
    T->>I: answer_host_call(call) on worker thread
    I->>H: dispatch in copied dspy context
    H-->>I: value or error
    I-->>T: {"value": ...} or {"error": ...}
    T->>R: fs.upload_file reply to /tmp/fleet/replies
    R->>R: poll reply, unlink, return to code
    R-->>T: FLEET_RESULT line
    T-->>M: result dict
    M-->>I: result dict plus transport_retries
    I-->>DSPy: value, FinalOutput, or CodeExecutionError
```

## The SUBMIT grounding guard

The guard addresses a specific failure: a model writes the answer's numbers into code as literals and
submits them, without any execution ever producing those numbers. `_check_grounded_submit` runs after
a task-phase `final`.

- `_figures` extracts number literals. `$` and thousands separators are allowed, and the match must not
  be part of an identifier. Literals without a decimal point and below 10 in absolute value carry no
  evidence and are ignored.
- `self._observed` accumulates figures from task inputs, stdout, and returned values, capped at 200,000
  distinct values. Bootstrap code does not observe, so DSPy's shim setup cannot seed the set.
- `_grounded(literal, value, observed)` compares at the precision the model typed. A typed `3.14` is
  grounded when some observed value rounds to `3.14` at two places; `3.142` requires three.
- Only figures that appear as literals in the submitting code and are not grounded are reported.
  Values formatted from computed variables never appear as literals and therefore pass.

On an ungrounded submit the guard sets `ungrounded_submit` on the span and emits an
`ungrounded_submit` event with up to 20 figures. Up to two rejections per namespace are blocking: it
increments `_ungrounded_rejections`, calls `record_submit_rejection`, sets the span outcome to
`ungrounded_submit_rejected`, and raises `CodeExecutionError` telling the model to compute or print the
values and submit from variables. Past the cap, the result is accepted and the event is emitted with
`rejected=false`, so a legitimate answer is never permanently blocked.

`learned_skill_note` is checked separately and never blocks. If the note contains typed, unobserved
figures, the span gets a `learned_note_warning` attribute and the Turn gets a
`learned_note_warning` event; the substantive fields are then checked on their own. This keeps a
speculative note from failing an otherwise grounded answer.

`SUBMIT` itself is supplied by the runtime. Without output fields it is `_submit`, which raises
`FinalOutput(kwargs)`. With output fields it is `_typed_submit(names)`, which accepts all-positional or
all-keyword values, rejects mixing, rejects a wrong field set, and raises `FinalOutput` with the
mapped dict. That is what makes positional `SUBMIT(a, b)` work for an RLM signature.

## Transport: host side

`src/fleet_rlm/sandbox/repl.py` contains the only call to `run_code` in the runtime.

`preamble()` is cached with `functools.cache` and concatenates three pieces: the Skill helper code from
`src/fleet_rlm/skills.py`, the workspace helper code from `src/fleet_rlm/workspace.py`, and the text of
`src/fleet_rlm/sandbox/runtime/repl.py`. `create_context` creates a `code_interpreter` context and runs
the preamble with a 60 second timeout. A preamble error deletes the context and raises
`RuntimeError("Sandbox interpreter preparation failed (<error name>)")`; it does not leave a half
prepared namespace around.

`run` wraps the payload as `_fleet_exec(<json>)` and issues one `run_code` with the caller's timeout.
A `_Protocol` instance receives every stdout chunk:

- `feed` appends to a buffer and splits on newlines, so a marker line may arrive across several
  messages.
- A `FLEET_RESULT ` line replaces `protocol.result` with the decoded dict.
- A `FLEET_CALL ` line starts a daemon thread named `fleet-host-call` that runs the host callback and
  uploads the JSON reply to `/tmp/fleet/replies/<call id>.json` with `fs.upload_file`. Running the tool
  on its own thread is what lets the websocket keep reading while the host works.
- `finish` handles a trailing partial line and joins workers with a 5 second bound.

If no result line arrives and `run_code` reported no error, `run` raises
`ExecutionOutcomeUnknownError("The sandbox interpreter returned no result")`. If `run_code` reported a
context-level error, it returns an error dict with the last 20,000 characters of traceback and the
error name. User code errors do not take this path, because the runtime catches them itself.

`with_retries` retries only transient Daytona failures: connection, timeout, rate-limit, and 5xx
status. It uses three attempts with jittered exponential backoff from 0.5 seconds, and a
`before_retry` hook so a retry can still observe cancellation. The docstring is explicit that
`run_code` must never be wrapped: a timed-out or disconnected execution may have run.

`is_transient` treats everything else as a real answer. A non-retryable error is returned to the
caller immediately.

## Transport: sandbox side

`src/fleet_rlm/sandbox/runtime/repl.py` is standard-library only and runs inside the sandbox image. It
is loaded once per context, then invoked as `_fleet_exec(payload_json)` for each execution.

`_STATE` holds the namespace, the real stdout stream, the host-call timeout, and the Skill receipts.
`_emit` writes one locked line to the real stdout, never to the capture buffer, so concurrent host
calls cannot interleave markers. Markers are `\x1eFLEET_CALL ` and `\x1eFLEET_RESULT `.

Why output is batched: Daytona turns each stdout `write()` into its own websocket message and drops
the connection on bursts of roughly 2,000 writes per second. A `print` in a loop would therefore kill
the transport. Instead:

- `contextlib.redirect_stdout` and `redirect_stderr` point at `BoundedBuffer` instances, each capped at
  100,000 characters with a `truncated` flag.
- The whole result, including captured output, is serialized once in a single `FLEET_RESULT` line.
- `MAX_BODY` is 2,000,000 bytes. A payload over `MAX_BODY - 1024` is replaced with a size-limit error
  instead of being sent.

`_run` validates before executing:

- Code must be a string of at most 1,000,000 bytes.
- Variables must be a dict of at most 1,000 string keys; tool names must be at most 64 valid,
  unreserved identifiers.
- `outputs`, when present, must be at most 64 valid identifiers.

The namespace is created once per context by `_make_namespace` and reused, which is what gives REPL
state persistence across iterations. It provides `WORKSPACE`, the three bridge lambdas, `SUBMIT`, the
Skill helpers wrapped for receipts, and the `workspace` and `WorkspaceDatasetView` objects when the
workspace helper defined them. It installs a copy of `builtins` whose `__import__` keeps `import dspy`
bound to this namespace's own facade, because DSPy's remote facade registers a process-global import.
Variables are merged only when they are valid identifiers, not keywords, and not reserved names or
tool names.

Execution semantics:

- The last top-level expression statement is popped and evaluated separately, so a bare expression
  becomes the returned `value` while earlier statements run as a module.
- `FinalOutput` is a `BaseException`, so user `except Exception` cannot swallow a SUBMIT. Its payload
  must serialize within the body limit; otherwise the run reports an error.
- Any other `BaseException` writes a traceback to the bounded stderr and returns `error` with
  `error_type`.
- The result always includes `stdout`, `stderr`, `final`, `has_value`, `value`, `skill_activity`, and
  `skill_activity_truncated`, plus `truncated` when either stream overflowed.

## Host-call polling

The sandbox side of a host call is a file poll, not a socket. `_bridge_call`:

1. Builds `{id, tool, args, kwargs}` with a random UUID and refuses a request body over `MAX_BODY`.
2. Emits one `FLEET_CALL` line.
3. Polls `/tmp/fleet/replies/<id>.json`, starting at 5 ms and backing off to 50 ms.
4. Treats an unreadable file as "not yet", since an upload may be in progress.
5. On success, unlinks the file and returns `reply["value"]`, or raises `RuntimeError` with a bounded
   error string.
6. On deadline, raises `TimeoutError("Host tool ... did not reply within Ns")`.

The per-call deadline is `min(600, execution timeout)`, passed down as `host_call_timeout`. This turns
a lost reply into an error the model can act on instead of a stall until the Turn watchdog fires.

## Timeouts and cancellation

| Situation | Behavior |
| --- | --- |
| Cell runs past the `run_code` timeout | The cell is interrupted and the context remains usable for later iterations |
| Context is deleted while a host call is pending | The execution ends; nothing is left waiting |
| Turn deadline passes | `check_turn` raises `TimeoutError`, marks the Turn cancelled, and no new execution starts |
| Root sandbox is stopped by `cancel_turn` | Remote Python is interrupted, including an infinite loop; cached contexts are cleared |
| Transport fails mid-execution | `run_namespace` stops the Turn, stops the sandbox, and raises `ExecutionOutcomeUnknownError` |

The distinction is deliberate: a cell timeout is a recoverable event inside one Turn, while a lost
transport is an unknown outcome that ends the Turn. Code is never replayed, because a second run could
duplicate side effects on the Volume or in a child sandbox.

## Skill helper receipts

The runtime wraps each Skill helper except `list_skills` with `_receipt_skill_helper`. A receipt is
appended in a `finally` block after the helper returns or raises, and it contains only the helper name,
the Skill name truncated to 64 characters, and a `completed` boolean. Instruction bodies, arguments,
and results are not recorded. Receipts are capped at 20 per execution; extra calls set
`skill_activity_truncated`.

Receipts are attached to every result, including a `SUBMIT` result, and reach the `sandbox.exec` span
outputs and the progressive-disclosure scorer. They show that a helper was actually invoked. They do
not establish that a script exited successfully, nor that the model followed the Skill's instructions.
See [Bundled and user Skills](systems--skills--bundled-and-user-skills).

## Entry points for modification

| Change | Location |
| --- | --- |
| Reserved names or tool-name rules | `DaytonaInterpreter.__init__` and `RESERVED_NAMES` in `src/fleet_rlm/sandbox/runtime/repl.py` |
| Builtin tool behavior or validation | `_BUILTINS`, `_llm_query`, `_llm_query_batched`, `_jev_decide_batched` |
| Event payloads for bridge calls | `_handle_host_call` |
| Span attributes and outcomes | `execute` |
| Grounding rule or rejection cap | `_FIGURE`, `_figures`, `_grounded`, `_check_grounded_submit`, `_MAX_UNGROUNDED_REJECTIONS` |
| Transport framing, retry, or reply path | `src/fleet_rlm/sandbox/repl.py` |
| Capture bounds, marker format, namespace setup | `src/fleet_rlm/sandbox/runtime/repl.py` |

Tests: `tests/sandbox/test_repl.py` covers state persistence, namespace isolation, single-message
output, bounded capture, SUBMIT forms, parallel host calls, host errors, facade import binding,
timeouts, and unknown outcomes. `tests/sandbox/test_interpreter.py` covers host-call context, native
code-agent manifests, `sandbox.exec` spans, Skill receipts, event redaction, transport failure, and
every grounding case.

## Key source files

| File | Role on this page |
| --- | --- |
| `src/fleet_rlm/sandbox/interpreter.py` | DSPy adapter, host dispatch, span, grounding guard |
| `src/fleet_rlm/sandbox/repl.py` | Preamble, contexts, marker protocol, retries, `ExecutionOutcomeUnknownError` |
| `src/fleet_rlm/sandbox/runtime/repl.py` | Sandbox-side execution, capture, bridge, receipts |
| `src/fleet_rlm/sandbox/manager.py` | `run_namespace`, `drop_namespace`, budget and cancellation semantics |
| `src/fleet_rlm/skills.py` | `SANDBOX_SKILL_HELPERS_CODE` used in the preamble |
| `src/fleet_rlm/workspace.py` | `WORKSPACE_CODE` and the dataset view bound into the namespace |

## Related

- [Sandbox](systems--sandbox)
- [Lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Delegation](systems--engine--delegation)
- [Workspace and datasets](systems--session-and-workspace--workspace-datasets)
- [Bundled and user Skills](systems--skills--bundled-and-user-skills)
- [Code-driven reasoning](features--code-driven-reasoning)
- [Tracing](how-to-monitor--tracing)
