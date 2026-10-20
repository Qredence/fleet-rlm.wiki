# Tracing

Active contributors: Zachary Bensalem

MLflow is the tracing backend. Each Turn opens one root span named `fleet_turn`,
and the work below it becomes a tree of manual spans and DSPy automatic spans.
The root span carries the experiment destination, so Sessions that trace to
different experiments can run in the same process without a race.

## Setup

`configure_mlflow_observability` in `src/fleet_rlm/observability.py` does four
things:

1. Sets the tracking URI when one is supplied.
2. Installs `sanitize_trace_span` as a span processor so captured inputs and
   outputs are bounded and redacted before export.
3. Sets the experiment, using a Unity Catalog trace location when the tracking
   URI starts with `databricks`.
4. Enables `mlflow.dspy.autolog` with `log_traces=True`, and disables trace
   logging from compile and eval.

The API calls this during lifespan startup in `src/fleet_rlm/api/app.py` and
fails fast if local MLflow is unreachable or no experiment ID is returned. GEPA
calls the same function with its own experiment.

## Destinations

`config/fleet.toml` defines the two profiles. `fleet cli` and `fleet serve` select
one with `--mlflow local|databricks`.

| Profile | Tracking | Experiment | Trace location |
| --- | --- | --- | --- |
| `local` | `http://127.0.0.1:<mlflow.local.port>` (default 5001) | `fleet-rlm-dev` | Local MLflow store under `.fleet/mlflow` |
| `databricks` | `databricks` | `/Shared/fleet-rlm-runtime` | `uscentral.fleet_observability`, prefix `fleet_rlm_runtime` |

Evaluation and optimization use separate experiment names and prefixes:
`fleet_rlm_eval` in the same schema, and `fleet_rlm_gepa` in the
`fleet_gepa` schema. The test and GEPA destinations are listed in the retention
runbook at `docs/runbooks/mlflow-trace-retention.md`. That runbook is the
procedure for manual Unity Catalog cleanup and cost preflight. It is not
automated by Fleet.

Local MLflow is started by `fleet cli` and stopped when the client exits. A
standalone `fleet serve` or `fleet trace verify` requires an MLflow server to be
running already.

## Trace lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Turn
    participant Engine
    participant Sandbox
    participant MLflow
    Client->>API: POST turn
    API->>Turn: run_turn on worker thread
    Turn->>MLflow: start_span fleet_turn
    MLflow-->>Turn: trace_id
    Turn->>Sandbox: reset budget and claim Turn
    Turn->>Turn: prepare inputs (nested spans)
    Turn->>Engine: engine(...)
    Engine->>Sandbox: sandbox.exec spans
    Engine-->>Turn: prediction with usage
    Turn->>MLflow: turn.commit span
    Turn->>Sandbox: write learned note span
    Turn->>MLflow: set outputs, route tag, preview
    Turn-->>API: turn_complete with trace_id
    API-->>Client: SSE turn_complete
```

The root span is created with `trace_destination=MlflowExperimentLocation(...)`
in `src/fleet_rlm/engine/turn.py`. Its `trace_id` is captured immediately so a
failure during preparation still reports a trace reference. The ID travels to
the client in the `turn_complete` event and in error or cancelled events when a
trace exists. It is also persisted in the Turn record and shown by the client as
`MLflow trace ID`.

The root span is closed only after `turn.commit`, the learned note write, and the
output payload. The output payload contains the answer, route, usage counters,
execution evidence, artifacts, and artifact changes. `compiled_program_digest` is
set as an attribute after the engine reload check, and the trace tag
`fleet.route` carries the effective route.

## Span taxonomy

| Span | Type | Where | Purpose |
| --- | --- | --- | --- |
| `fleet_turn` | CHAIN | `src/fleet_rlm/engine/turn.py` | Root span for one Turn |
| `turn.prepare_inputs` | CHAIN | `src/fleet_rlm/engine/turn.py` | Groups all preparation work |
| `turn.load_context` | CHAIN | `src/fleet_rlm/engine/turn.py` | Load Session history and memory |
| `turn.sync_skills` | CHAIN | `src/fleet_rlm/engine/turn.py` | Sync Skills into the workspace |
| `turn.workspace_inputs` | CHAIN | `src/fleet_rlm/engine/turn.py` | Collect workspace manifest inputs |
| `turn.replay_files` | CHAIN | `src/fleet_rlm/engine/turn.py` | Read files for a selected replay only |
| `turn.reviewed_memories` | CHAIN | `src/fleet_rlm/engine/turn.py` | Load reviewed memories |
| `turn.skill_catalog` | CHAIN | `src/fleet_rlm/engine/turn.py` | Build the Skill catalog |
| `turn.capture_replay` | CHAIN | `src/fleet_rlm/engine/turn.py` | Encode an immutable replay snapshot |
| `turn.commit` | CHAIN | `src/fleet_rlm/engine/turn.py` | Persist the Turn, memory, and replay |
| `turn.write_learned_note` | CHAIN | `src/fleet_rlm/engine/turn.py` | Write the learned note to the shared mount |
| `sandbox.exec` | TOOL | `src/fleet_rlm/sandbox/interpreter.py` | One generated Python execution |
| `sandbox.child_prepare` | TOOL | `src/fleet_rlm/sandbox/manager.py` | Reserve and provision a child sandbox |
| `sandbox.input_copy` | TOOL | `src/fleet_rlm/sandbox/manager.py` | Copy selected inputs to a child |
| `sandbox.input_read` | TOOL | `src/fleet_rlm/sandbox/manager.py` | Read a parent input file |
| `sandbox.input_write` | TOOL | `src/fleet_rlm/sandbox/manager.py` | Write an input into the child |
| `sandbox.provision` | TOOL | `src/fleet_rlm/sandbox/manager.py` | Create or resume the Daytona sandbox |
| `sandbox.namespace_prepare` | TOOL | `src/fleet_rlm/sandbox/manager.py` | Prepare a namespace before execution |
| `skills.inspect_remote` | TOOL | `src/fleet_rlm/skills.py` | Inspect remote Skill files |
| `skills.upload` | TOOL | `src/fleet_rlm/skills.py` | Upload Skill files |
| `typesafe_route_selection` | LLM or CHAIN | `src/fleet_rlm/engine/programs.py` | Jev route decision |
| `typesafe_skill_selection` | LLM | `src/fleet_rlm/engine/programs.py` | Jev Skill relevance decision |
| `jev_batch_decisions` | LLM | `src/fleet_rlm/sandbox/interpreter.py` | Batched in-sandbox decisions |
| LM and module spans | LLM and CHAIN | DSPy autolog | Model calls and predictor modules |

Child lifecycle spans set `agent_id`, `parent_agent_id`, `child_agent_id`, and
`sandbox_id`, and never record credentials, file contents, or the manager itself.
`sandbox.exec` sets `phase`, `namespace`, `execution_id`, `agent_id`,
`parent_agent_id`, `sandbox_id`, `transport_retries`, `host_calls`, `outcome`,
and `remote_error_type` when relevant. Its inputs contain the redacted code and
its outputs contain bounded stdout, stderr, value, and error fields.

A failed remote Python execution marks its `sandbox.exec` span with
`outcome=remote_code_error`, increments `sandbox_errors`, and raises. The span
stays failed even if the surrounding program catches the error, retries, and the
Turn eventually completes. The root `fleet_turn` span can therefore be successful
while one or more child execution spans are errors. Read both levels.

## Inspecting traces

- `/trace` in the terminal client shows the most recent persisted Turn trace ID
  from Session history. The client also prints the ID on `turn_complete`.
- `fleet trace verify <trace_id> --scope runtime|evaluation|optimization` flushes
  pending exports, reads the trace back, checks the Unity Catalog location for
  Databricks mode, and reports the span count. The implementation is
  `_trace_verify_command` in `src/fleet_rlm/cli.py`.
- `fleet eval label <trace_id>` attaches review labels to a trace for evaluation
  and GEPA. Only approved, replay-backed traces enter the optimization dataset.

A local trace that is not yet flushed may be missing on readback. The verify
command calls `mlflow.get_trace(..., flush=True)` for that reason. For Databricks
use the fully qualified `trace:/...` reference that MLflow returns.

## Retention and sensitivity

Traces can contain prompts, code, stdout, and tool payloads even after redaction.
Treat them as sensitive. Local traces live under `.fleet/mlflow` until the store
is removed. Unity Catalog traces persist until the manual procedure in
`docs/runbooks/mlflow-trace-retention.md` is run under a governed identity.
Selected replay snapshots have a separate 30 day startup prune in the Store and
are not covered by that runbook.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability.py` | MLflow configuration, span sanitization, redaction |
| `src/fleet_rlm/engine/turn.py` | Root span, preparation spans, commit, trace ID |
| `src/fleet_rlm/sandbox/interpreter.py` | `sandbox.exec`, decision span, failure outcome |
| `src/fleet_rlm/sandbox/manager.py` | Child and sandbox lifecycle spans |
| `src/fleet_rlm/lm_usage.py` | Token usage attributes on LM spans |
| `src/fleet_rlm/api/app.py` | Startup tracing configuration |
| `src/fleet_rlm/cli.py` | `fleet trace verify` and label commands |
| `config/fleet.toml` | Local and Databricks trace destinations |
| `docs/runbooks/mlflow-trace-retention.md` | Manual trace cleanup procedure |

## Related

- [Monitoring](how-to-monitor)
- [Logging](how-to-monitor--logging)
- [Metrics](how-to-monitor--metrics)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Observability and traces](features--observability-and-traces)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Deployment](deployment)
