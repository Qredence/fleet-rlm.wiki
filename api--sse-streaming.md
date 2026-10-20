# SSE streaming

Active contributors: Zachary Bensalem

`POST /sessions/{session_id}/turn` returns `text/event-stream`. Each SSE `data:`
line is one JSON envelope with a monotonic sequence number. Events are live
activity, not a durable replay log; committed Turn outcomes live in PostgreSQL
and are read through `/sessions/{id}/history` and
`/sessions/{id}/turns/{turn_id}`.

## Purpose

The stream lets the terminal client show preparation, routing, model calls,
sandbox code, host tool calls, budget use, and the final answer while a Turn
runs. It is intentionally not a private chain-of-thought channel: predictor
outputs are omitted, reasoning text is redacted and capped, and tool previews are
bounded.

## Wire envelope

`Envelope.wrap` in `src/fleet_rlm/api/events.py` builds every event:

| Field | Meaning |
| --- | --- |
| `version` | Envelope version, currently `1`. |
| `event` | Event type name. |
| `session_id` | Session that owns the Turn. |
| `turn_id` | Turn identifier generated for this request (or the replayed Turn's original ID). |
| `agent_id` | Child agent that produced the event, when the envelope has one. |
| `parent_agent_id` | Parent agent of that child, when known. |
| `sandbox_id` | Root or child sandbox associated with the event. |
| `seq` | Per-stream monotonic sequence starting at 1. Also used as the SSE `id`. |
| `timestamp` | Wall-clock time in seconds. |
| `payload` | The event fields without `event`. |

The same payload fields are also spread at the top level. This flat form is kept
for compatibility with existing clients; new code should read `payload`.

Activity events from child agents additionally carry the manager identity
(`agent_id`, `parent_agent_id`, `sandbox_id`) captured at call start, so the same
event can be attributed without a separate lookup.

## Event catalog

| Event | Producer | Notable fields |
| --- | --- | --- |
| `turn_status` | `src/fleet_rlm/api/routes/turns.py` | `phase` (`preparation` at stream start). |
| `module_start` | DSPy callback | `call_id`, `module`, `parent_call_id`, agent identity. |
| `module_end` | DSPy callback | `call_id`, `ok`, `error_type`, `duration_ms`; no predictor outputs. |
| `lm_start` | DSPy callback | `call_id`, `model` (capped), `parent_call_id`. |
| `lm_end` | DSPy callback | `call_id`, `ok`, `error_type`, `duration_ms`, optional `usage`, optional redacted `reasoning`. |
| `tool_start` | DSPy callback or host bridge | `call_id`, `tool`, `source` (`dspy` or `sandbox_bridge`), bounded `inputs`, optional `namespace`. |
| `tool_end` | DSPy callback or host bridge | `call_id`, `tool`, `source`, `ok`, `error_type`, `duration_ms`, bounded `output`. |
| `repl_code` | Sandbox interpreter | `code` (redacted, capped), `namespace`, `execution_id`, `phase` (`bootstrap` or `task`). |
| `repl_output` | Sandbox interpreter | `namespace`, `execution_id`, `phase`, `duration_ms`, `stdout`, `stderr`, bounded `value`, `error`, `error_type`, `outcome`. |
| `triage_decision` | Engine routing | `mode`, `route`, `summary`, `evidence`. |
| `budget_update` | Sandbox manager | `lm_calls`, `sandbox_errors`, `submit_rejections`, `budget_breakdown`, `max_llm_calls`. |
| `learned_note_warning` | Interpreter guard | `namespace`, `field` (`learned_skill_note`), bounded `figures`. |
| `ungrounded_submit` | Interpreter guard | `namespace`, `figures`, `rejected`. |
| `turn_complete` | Turn runner | `answer`, `route`, `learned_skill_note`, `artifacts`, optional `trace_id`, plus usage counters. |
| `error` | Turn runner | `request_id`, sanitized `error`, optional `trace_id`. |
| `turn_cancelled` | Turn runner | Same shape as `error`, emitted when the Turn observed cancellation. |

Details that matter:

- `usage` on `lm_end` is present only when the provider reports usage. It
  contains numeric `prompt_tokens`, `completion_tokens`, `total_tokens`, and
  `reasoning_tokens` when available.
- `tool_start` and `tool_end` share `call_id`. A host-bridged call and a DSPy
  callback can nest; `parent_call_id` is present on DSPy callback events.
  Predictor facade calls and semantic `llm_query` calls report
  `[predictor payload omitted]` instead of internals.
- `repl_code` and `repl_output` share `execution_id`, `namespace`, and `phase`.
  `repl_output.outcome` distinguishes `remote_code_error` from
  `ungrounded_submit_rejected`, so a host rejection is not shown as a Python
  failure during recovery. `error` is true when the response failed or was
  empty.
- `triage_decision.summary` describes the selected route or an enforced
  fallback. It is not a model's private chain-of-thought.
- `learned_note_warning` does not block submission and does not establish that
  the note is correct. Blocking figure rejections appear as
  `ungrounded_submit`; after two blocking rejections in one namespace the
  interpreter accepts the submission and still emits the event with
  `rejected: false`.
- `turn_complete` includes host-owned `lm_calls`, `sandbox_errors`,
  `submit_rejections`, and `budget_breakdown`. `lm_calls` means shared budget
  units, not visible model requests. Breakdown keys are `generation_query`,
  `routing`, `skill_selection`, and `other_decisions`, and their values sum to
  `lm_calls`.
- `turn_complete.artifacts` is the host-observed artifact list. A `trace_id` is
  present only when MLflow tracing is configured and the trace was recorded.
- The failure event is `error` for ordinary failure and `turn_cancelled` when the
  manager's cancellation flag is set. Both are sanitized: an idempotency
  conflict reveals its message, any other failure reports a request ID only.
- A replayed idempotency outcome re-emits the stored `turn_complete` or an
  `error` stating that the earlier outcome was uncertain or failed.

## Streaming mechanics

The route creates a bounded `asyncio.Queue` of 100 events and an
`SSERuntimeCallback` bound to the running loop and the Session's sandbox manager.
`run_turn` executes in the default executor.

Backpressure is applied to the producer, not by dropping events. The callback
schedules `queue.put` on the loop and waits up to 30 seconds; a timeout cancels
the put and raises `TimeoutError("SSE consumer is too slow")` in the worker. That
turns a stalled client into a failed Turn rather than a silent gap in events.

Every event is yielded as `ServerSentEvent(data=wrapped, id=str(wrapped["seq"]))`.
The stream starts with a `turn_status` preparation event regardless of the
Turn's progress. Starlette may also emit SSE comment keep-alives on the
connection; clients should ignore comment lines.

Disconnect handling:

- The reader waits up to 15 seconds for a queued event before checking
  `request.is_disconnected()`.
- On disconnect, the route calls `sandbox_mgr.cancel_turn` on a worker thread.
  This requests remote cancellation; it does not merely abandon a local future.
- The `finally` block stops the callback, cancels if the Turn is still running,
  waits for the executor future to finish, and only then releases the Session
  lock. Sandbox work is allowed to drain so the next request does not overlap a
  still-running cell.
- Reconnection does not automatically retry side effects. Use an idempotency key
  and the durable Turn status route if a response is lost.

There are no independent 120-second bridge or 180-second execution-read
timeouts. Long-running Python and host-tool calls run until completion or
cancellation. The shared `FLEET_TURN_TIMEOUT_SECONDS` watchdog still bounds the
whole Turn.

Failure of the sandbox transport makes the outcome unknown. The Turn aborts, and
Fleet does not replay code or claim a result. The stream then ends with `error`
or `turn_cancelled`; durable status reflects the terminal state.

```mermaid
sequenceDiagram
    participant Client
    participant Route as Turn route
    participant Worker as run_turn thread
    participant SB as Daytona sandbox
    participant Q as Event queue

    Client->>Route: POST /sessions/{id}/turn
    Route->>Route: acquire Session turn_lock
    Route->>Q: turn_status (preparation)
    Route-->>Client: SSE seq 1
    Route->>Worker: executor run_turn(...)
    Worker->>SB: prepare namespace, run code
    Worker->>Q: triage_decision / budget_update
    Worker->>Q: repl_code, tool_start, lm_end
    Worker->>Q: repl_output, tool_end
    Route-->>Client: SSE events in seq order
    Worker->>Q: turn_complete (answer, route, artifacts, trace_id)
    Route-->>Client: SSE final event
    Route->>Route: close callback, release lock
    Note over Client,Route: Disconnect calls cancel_turn and waits for sandbox drain
```

## Event ordering and durability

`seq` is monotonic for one stream only. Gaps after a reconnect are expected
because events are not persisted. `/history` retains committed Turn outcomes,
and `/sessions/{id}/turns/{turn_id}` returns the durable status for a specific
Turn, including while another worker owns the Session.

Idempotent replays use the original persisted `turn_id` for the outcome event,
so a client that lost the stream can query the status route with the ID it saw
before. The retry's own preparation ID is not the durable outcome ID.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/events.py` | `SSERuntimeCallback`, `Envelope`, redacted reasoning and tool previews |
| `src/fleet_rlm/api/routes/turns.py` | Queue, stream loop, disconnect polling, cancellation, lock release |
| `src/fleet_rlm/engine/turn.py` | `turn_complete`, `error`, `turn_cancelled` emission |
| `src/fleet_rlm/sandbox/interpreter.py` | `repl_code`, `repl_output`, bridged `tool_start`/`tool_end` |
| `src/fleet_rlm/sandbox/manager.py` | `budget_update` and usage counters |
| `src/fleet_rlm/engine/programs.py` | `triage_decision` |
| `src/fleet_rlm/observability.py` | `activity_text` and `activity_preview` redaction |
| `docs/reference/http-api.md` | User-facing streaming reference |

## Related

- [HTTP API](api)
- [Endpoints](api--endpoints)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Observability and traces](features--observability-and-traces)
- [Workspace and file handling](features--workspace-file-handling)
- [Security](security)
