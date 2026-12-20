# Tracing

Fleet-RLM captures turn and optimization traces in MLflow through a custom policy in `backend/src/fleet_rlm/tracing.py`, and surfaces a redacted subset as per-run "Activity" evidence in the browser. MLflow is optional: turns run without it, and capture failures do not interrupt chat.

## How to enable tracing

1. Start MLflow locally with `make mlflow` (`docker compose up -d mlflow`, MLflow 3.18.0 on `127.0.0.1:5001` with sqlite backend and served artifacts).
2. Set `FLEET_MLFLOW_TRACKING_URI=http://127.0.0.1:5001` and optionally `FLEET_MLFLOW_EXPERIMENT` (default `fleet-rlm`).
3. Restart the backend. Startup enters the `tracking_client` context from `opt_runner` when the URI is set; if MLflow is not yet reachable, `tracking_pending` stays true and turns run with `without_tracing()` until async delivery verifies.

API optimization jobs use the `<chat-experiment>-optimization` experiment. The standalone optimizer uses `FLEET_MLFLOW_EXPERIMENT`.

## Trace structure

- **`fleet.turn`** (root span per admitted chat): tags `fleet.run_id`, `fleet.trace.kind=turn`, `fleet.outcome`, `fleet.error.stage`; MLflow session metadata `mlflow.trace.session`; request/response preview capped at 768 bytes.
- **`fleet.memory.consolidate`**: separate span carrying the same run and session IDs and `fleet.parent_trace_id` when the chat trace was recorded.
- **Model, wrapper, adapter, and tool spans**: structure and timing; interactive capture records redacted model messages and replies plus tool arguments and results, with each input/output capped at 16 KiB of serialized UTF-8. Reported token usage attaches to model spans; DSPy cache hits contribute no billed tokens, and unavailable usage is marked on the span.
- **Error handling**: Fleet spans record error classes and omit exception bodies, stacks, and binary attachments.
- **DSPy autologging** runs under the same `fleet.turn` context. `backend/src/fleet_rlm/tracing.py` implements `Fleet` capture policy, `bounded_capture()`, `without_tracing()`, `capture()`, `span()`, `record()`, and `payload()`.

## Reading traces

- Chat turns emit a `data-turn-details` frame with `trace_url`; the browser links to it. `GET /api/traces/{trace_id}/link` resolves a trace link only for a trace in the configured experiment and reachable within 3 seconds.
- Find traces by `fleet.run_id` or the MLflow session id. `docs/evaluation.md` and `docs/architecture.md#tracing` describe the capture policy and experiments.
- `GET /api/sessions/{session_id}/runs/{run_id}/trace?offset=N` returns redacted historical span evidence pages from the stored trace; it checks experiment, run tag, kind, and session metadata first and returns `{spans: []}` on mismatch or MLflow outage. The last span `id: "omitted"` signals a `next_offset` marker.

## Full capture for fixtures

`FLEET_MLFLOW_FULL_TRACE_CAPTURE=true` retains the DSPy task, context, and outputs needed to reconstruct examples, for synthetic chat replay only. `Settings.require_named_fixture_experiment` rejects the default, blank, or `fleet-rlm` experiment names in that mode. To include raw Daytona SDK transport spans in that fixture experiment, also set `FLEET_DAYTONA_OTEL_ENABLED=true` and `MLFLOW_USE_DEFAULT_TRACER_PROVIDER=false`. Interactive MLflow uses Fleet Daytona spans with sanitized failure details.

## Activity evidence (always on)

Separately from MLflow, `backend/src/fleet_rlm/activity.py` (`RunActivity`) records bounded structured evidence per turn: Python calls and outputs, delegated children, Skill routing, memory retrieval, web calls, artifact publication, and finalization. `evidence_secrets` builds the redaction set from `Settings`. Rows are capped at 16 KiB and a turn at 128 KiB; private fields and `<think>`-style blocks are stripped before public replay. The browser Activity panel renders these rows, and they are persisted in `runs.ui_parts` for reload.

## Related pages

- [How to monitor](how-to-monitor)
- [Logging](how-to-monitor--logging)
- [Agent runtime](systems--agent-runtime)
- [Optimization](systems--optimization)
- [Security](security)
- [Debugging](how-to-contribute--debugging)
