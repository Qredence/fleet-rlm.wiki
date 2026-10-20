# Observability and traces

Active contributors: Zachary Bensalem

Every Turn creates one MLflow trace rooted at `fleet_turn`. The trace carries the prepared inputs,
the route and mode, host-recorded usage and execution evidence, artifact changes, and a preview for
the trace list. The client can show the trace ID, and operators can verify that a trace is readable
from its configured destination.

## Purpose

Observability answers three questions without trusting the model's own claims:

- What ran, on which route, with which configuration?
- How many shared budget units and sandbox failures did the Turn consume?
- Where did this Turn's trace go, and can it be read back?

Tracing is not required for serving. A failure to export telemetry does not turn a correct answer
into a failed Turn, but a missing trace does remove the operator's ability to inspect that Turn.

## MLflow profiles

Fleet selects an MLflow profile at command start. The profile chooses a tracking destination and,
for Databricks, a Unity Catalog trace location.

| Profile | Storage | Typical use |
| --- | --- | --- |
| `local` | Local tracking server on port 5001 with data under `.fleet/mlflow` | `fleet cli`, ordinary development |
| `databricks` | Databricks managed MLflow; traces in Unity Catalog | `fleet cli databricks`, evaluation, optimization |

In the Databricks profile, runtime, evaluation, and optimization use separate experiment, schema,
and table-prefix settings. Each trace is started with an explicit `trace_destination` rather than a
process-wide `mlflow.set_experiment`, so concurrent Sessions tracing to different experiments do
not race.

`configure_mlflow_observability` sets the tracking URI, registers the sanitizing span processor,
selects the experiment, and enables DSPy autolog with compile and eval trace capture disabled.
Tracking initialization must succeed before the API reports readiness. `/health` exposes the
non-secret MLflow destination so a client can reject reuse of an incompatible server.

## Trace identity

The root span sets `client_request_id` to the Turn ID, so a stream event, a stored Turn, and its
trace share one identifier. It also stores:

- Trace metadata `mlflow.trace.session` = Session ID.
- Tag `fleet.execution_mode`.
- Tag `fleet.idempotency_key`.
- Tag `fleet.configuration_digest`.
- Tag `fleet.route` and the request and response previews.

A trace ID is surfaced when an MLflow experiment destination is configured for the Turn. It appears
in the terminal via `/trace`, which reads the most recent persisted Turn, and in the SSE
`turn_complete` event as `trace_id`. Failed Turns include the trace ID when one was created.

`fleet trace verify <trace-id> [--scope runtime|evaluation|optimization] [--mlflow local|databricks]`
flushes pending asynchronous writes, reads the trace back, checks the stored span count, and in the
Databricks profile verifies both the experiment binding and the trace's Unity Catalog location.

## Span taxonomy

```mermaid
graph TD
    ROOT[fleet_turn] --> PREP[turn.prepare_inputs]
    PREP --> CTX[turn.load_context]
    PREP --> SK[turn.sync_skills]
    SK --> INSPECT[skills.inspect_remote]
    SK --> UPLOAD[skills.upload]
    PREP --> WS[turn.workspace_inputs]
    PREP --> RP[turn.replay_files]
    PREP --> MEM[turn.reviewed_memories]
    PREP --> CAT[turn.skill_catalog]
    ROOT --> CAP[turn.capture_replay]
    ROOT --> ROUTE[typesafe_route_selection]
    ROOT --> SELECT[typesafe_skill_selection]
    ROOT --> DEC[jev_batch_decisions]
    ROOT --> EXEC[sandbox.exec]
    ROOT --> CHILD[sandbox.child_prepare]
    CHILD --> CP[sandbox.provision]
    CHILD --> CPREP[sandbox.namespace_prepare]
    CHILD --> CIN[sandbox.input_copy]
    CIN --> CREAD[sandbox.input_read]
    CIN --> CWRITE[sandbox.input_write]
    ROOT --> COMMIT[turn.commit]
    ROOT --> NOTE[turn.write_learned_note]
```

| Span | What it covers |
| --- | --- |
| `fleet_turn` | Root Turn span; inputs, routing, outputs, artifact changes, program digest |
| `turn.prepare_inputs` | Context, Skills, workspace, memories, and catalog preparation |
| `turn.load_context` | History and memory summary read from the Store |
| `turn.sync_skills` | Bundled and user Skill synchronization |
| `skills.inspect_remote` / `skills.upload` | Existing Skill digest check and batched upload |
| `turn.workspace_inputs` | Remote workspace digests and environment hints |
| `turn.replay_files` | Opted-in replay file reads and digest verification |
| `turn.reviewed_memories` | Reviewed memory lookup |
| `turn.skill_catalog` | Stage-1 catalog generation |
| `turn.capture_replay` | Immutable snapshot construction |
| `sandbox.exec` | One `run_code` call through result interpretation |
| `sandbox.child_prepare` | Child allocation, provisioning, and input copy |
| `sandbox.provision` / `sandbox.namespace_prepare` | Daytona sandbox and interpreter namespace lifecycle |
| `sandbox.input_copy` / `input_read` / `input_write` | Child input transfer with source and target lineage |
| `typesafe_route_selection` | Triage decision and its evidence |
| `typesafe_skill_selection` | Batched Skill relevance decisions |
| `jev_batch_decisions` | Per-item batched decisions inside the sandbox |
| `turn.commit` | Durable Turn transaction |
| `turn.write_learned_note` | Shared note write |

Lifecycle spans record identity and numeric transfer metadata, never file contents or credentials.
A `sandbox.exec` span records bounded redacted code and output, namespace identity, host-call
count, and outcome. Remote Python errors mark it failed even when the model recovers and the Turn
succeeds.

## Usage accounting

Host counters, not model claims, drive reporting and scoring:

| Counter | Meaning |
| --- | --- |
| `lm_calls` | Shared budget units: generation/query completions, routing, Skill decisions, other metered decisions |
| `budget_breakdown` | `generation_query`, `routing`, `skill_selection`, `other_decisions` |
| `sandbox_errors` | Remote Python failures |
| `submit_rejections` | Blocking host submission rejections |

`lm_calls` is not a count of visible provider requests. The categories sum to it. Learned-note
warnings carry no penalty. The counters cover the whole child tree and accompany root outputs,
`turn_complete`, and persisted Turn records.

Token usage comes from per-call native DSPy usage scopes (`LMUsageCallback` in
`src/fleet_rlm/lm_usage.py`). Each scope annotates the active MLflow LM span and rolls up once, so
nested module totals are not summed twice. TypeSafe decision groups use separate scopes and annotate
their manual spans. Failed calls retain any reported usage. Missing usage and monetary cost remain
unknown; Fleet does not derive a total when only one of the prompt or completion counts is present.

## Redaction and its limits

Framework-captured inputs and outputs pass through `sanitize_trace_span` before export. The
sanitizer:

- Replaces values whose keys look like passwords, secrets, tokens, authorization, cookies, API
  keys, credentials, thoughts, or scratchpads.
- Redacts bearer tokens and labelled credential assignments inside strings.
- Decodes base64 artifact payloads before recursive redaction, or replaces them with a binary
  marker.
- Limits strings to 20,000 characters, nodes to 200, dictionaries and lists to bounded sizes, and
  nesting depth to 8.

Activity previews use a stricter key matcher that also drops reasoning-keyed data, and they omit
arbitrary object representations. Trace export retains `reasoning` text after credential redaction
for debugging.

Neither path is a data-loss-prevention boundary. Unlabelled secrets in free text, model-printed
file contents, and unusual encodings may survive. Treat traces and artifacts as potentially
sensitive even when redaction is enabled, and verify with synthetic canaries before enabling live
Databricks export.

## Retention

Local MLflow data persists under `.fleet/mlflow`. The Databricks profile stores traces in Unity
Catalog tables whose retention is managed by the deployment, not by Fleet. Manually scheduled
cleanup and the 30-day replay snapshot expiry are separate concerns; see the
[MLflow trace retention runbook](../../docs/runbooks/mlflow-trace-retention.md) and
[Tracing](how-to-monitor--tracing).

## Entry points for modification

- Change destination setup or sanitization in `src/fleet_rlm/observability.py`.
- Change root attributes, previews, or span names in `src/fleet_rlm/engine/turn.py`.
- Change execution or lifecycle spans in `src/fleet_rlm/sandbox/manager.py` and
  `src/fleet_rlm/sandbox/interpreter.py`.
- Change usage attribution in `src/fleet_rlm/lm_usage.py`.
- Change readback checks in `src/fleet_rlm/cli.py`.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/observability.py` | Redaction helpers, span sanitizer, MLflow configuration |
| `src/fleet_rlm/lm_usage.py` | Usage callbacks, decision usage scopes |
| `src/fleet_rlm/engine/turn.py` | Root span, preparation spans, trace tags and previews |
| `src/fleet_rlm/sandbox/manager.py` | Execution, child, and lifecycle spans |
| `src/fleet_rlm/sandbox/interpreter.py` | `sandbox.exec` outcome and submit flags |
| `src/fleet_rlm/api/events.py` | Streams usage and `turn_complete` fields |
| `src/fleet_rlm/cli.py` | `fleet trace verify` |
| `src/fleet_rlm/tui/commands.py` | `/trace` |
| `tests/lite/test_observability.py` | Redaction and sanitizer behavior |
| `tests/lite/test_mlflow_profiles.py` | Profile selection and destination checks |

## Related

- [Tracing](how-to-monitor--tracing)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Sandbox](systems--sandbox)
- [SSE streaming](api--sse-streaming)
- [GEPA self-improvement](features--gepa-self-improvement)
- [Hybrid routing](features--hybrid-routing)
- [Glossary](overview--glossary)
