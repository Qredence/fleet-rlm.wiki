# Debugging

Debugging Fleet means answering two questions: what did the server try to do, and what actually
happened in the sandbox. Logs answer the first; traces, durable Turn records, and execution output
answer the second.

Active contributors: Zachary Bensalem

## Logs

| Log | Written by | Contains |
| --- | --- | --- |
| `.fleet/logs/server.log` | `src/fleet_rlm/launcher.py` | API process output when the server is client-managed |
| `.fleet/logs/mlflow.log` | `src/fleet_rlm/launcher.py` | Local MLflow tracking server output |
| Process stdout/stderr | standalone `fleet serve` | Same server logs without a file |

Modules log with `logging.getLogger(__name__)`. Redaction helpers in `src/fleet_rlm/observability.py`
strip labeled credentials from previews, but logs and traces can still contain sensitive workspace
text. Treat them accordingly.

## Diagnose a failed Turn

1. **Read the durable record.** `GET /sessions/{session_id}/turns/{turn_id}` returns status and
   outcome from PostgreSQL without taking the session lease, so it works even while another worker
   owns the Session. In the TUI, `/turn` or `/turn <turn-id>` does the same.
2. **Read history.** `GET /sessions/{id}/history` or `/history` shows committed Turns. A missing
   Turn is not a rolled-back Turn; an interrupted stream is labeled unknown.
3. **Open the trace.** `/trace` finds a trace ID in saved history; completion events also carry
   `trace_id`. Use `uv run fleet trace verify <trace-id> --scope runtime` to force a readback.
4. **Inspect execution spans.** `sandbox.exec` spans contain bounded code/output and outcome.
   `repl_output.outcome` distinguishes `remote_code_error` from `ungrounded_submit_rejected`.

## Common failure classes

| Symptom | Likely cause | Where to look |
| --- | --- | --- |
| Server exits during startup | Tracking initialization failed; config frozen at startup rejects invalid files | `.fleet/logs/server.log`, `src/fleet_rlm/api/app.py`, `src/fleet_rlm/config.py` |
| Client refuses to reuse a running server | MLflow backend, tracking URI, experiments, or trace location mismatch | `src/fleet_rlm/launcher.py` |
| `409` on workspace/session calls | A Turn holds the session lock | `src/fleet_rlm/api/deps.py` |
| Turn aborts with unknown outcome | Sandbox transport failed after code may have run | `src/fleet_rlm/sandbox/repl.py`, trace `sandbox.exec` |
| `IdempotencyConflictError` | Same key reused for a different task | `src/fleet_rlm/store/db.py` |
| Model selection `422` or `503` | Model not discoverable, not chat-capable, or discovery failed | `src/fleet_rlm/api/routes/sessions.py` |
| Lease loss | Worker lost ownership; runtime evicted and rebuilt on next request | `src/fleet_rlm/session.py` |
| Stream closed mid-Turn | Client requested remote cancellation | `src/fleet_rlm/api/events.py` |
| Repeated `ungrounded_submit` | Figures appear only as code literals, never observed | `src/fleet_rlm/sandbox/interpreter.py` |

## Useful switches

- `/replay on` records an immutable snapshot for later review and possible optimization. Off by
  default; retains workspace bytes.
- `/config` shows effective non-secret settings, sources, and digest.
- `uv run fleet trace verify <id> --scope evaluation|optimization` checks the other configured
  experiments.
- `scripts/verify_runtime_live.py` and `scripts/verify_gepa_live.py` are live verification helpers,
  not part of the quality gate.

## Debugging sandbox behavior

The sandbox-side runtime (`src/fleet_rlm/sandbox/runtime/repl.py`) emits one `FLEET_RESULT` line per
execution and one `FLEET_CALL` line per host call. If output is missing, check whether the transport
failed (unknown outcome) or the code produced no stdout. Do not replay code to "see what happens";
a failed transport means the side effects are unknown.

## Related

- [Tracing](how-to-monitor--tracing)
- [Logging](how-to-monitor--logging)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
