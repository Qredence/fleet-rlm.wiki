# Native streaming
Active contributors: Zachary BENSALEM

Fleet streams native execution evidence, not a second provider-specific token
protocol. The RLM runner observes interpreter actions and host Tools as they
occur, then reconciles the completed DSPy trajectory to fill omissions or
correct provisional observations. `api/sse.py` is the only owner of the public
AI SDK UI v1 projection.

## Evidence path

```mermaid
flowchart LR
    D["DSPy RLM"] --> I["Daytona interpreter observer"]
    D --> C["callback reasoning"]
    D --> T["wrapped host Tools"]
    D --> P["Prediction.trajectory"]
    I --> R["Runtime Event recorder"]
    C --> R
    T --> R
    P --> X["trajectory reconciliation"]
    X --> R
    R --> S["SSE typed chunks"]
    R --> H["durable CommittedTurn parts"]
```

## What appears live

The operator may see:

- Run start and phase statuses;
- Skill activation and progressive loading;
- step boundaries;
- bounded public reasoning;
- generated interpreter code and output;
- host Tool input/output/error views;
- Attachment reads and warnings;
- Artifact metadata when publication succeeds;
- bounded usage and structured results; and
- incremental or final answer text.

The `rlm.verbose` policy controls DSPy host logging only. It does not disable
typed Runtime Events or terminal delivery. MLflow is a separate, fail-soft
engineering trace and is not the product evidence transport.

## Observation and reconciliation

Interpreter observations can be incremental. RLM code/output events carry
`stream_id`, `is_delta`, and `is_final`; the projector preserves one stable
part ID for a step. When DSPy's completed `Prediction.trajectory` disagrees
with provisional live details, Fleet emits only the needed canonical
correction. Identical details are not duplicated. A closed live reasoning part
is followed by a distinct `id:canonical` part rather than being reopened.

The completed trajectory is normalized strictly: each step has string
`reasoning`, `code`, and `output` fields, bounded by the selected output
policy. The prediction itself is not mutated. Durable normalization merges
delta output into one output part and retains semantic evidence separately from
the wire chunks.

## Transport behavior

The UI union contains `reasoning-*`, `text-*`, dynamic Tool chunks, and
`data-*` evidence chunks. Every frame is validated before serialization. The
normal sequence is:

```text
start
  -> start-step / evidence / finish-step (repeated)
  -> text-start / text-delta / text-end
  -> finish(stop)
  -> [DONE]
```

Failures emit `error` then `finish(error)`. Cancellation emits one `abort` and
stops. The preparation status prelude is transient and is not part of this
durable evidence sequence.

Fleet intentionally does not use `dspy.streamify` token streaming. The
provider-native token stream would introduce another delta grammar and producer
cost; per-iteration interpreter/callback observations plus canonical trajectory
reconciliation are the supported operator stream.

## Safety and bounds

All public reasoning, code, output, Tool payloads, and result fields are
bounded. Tool wrappers expose only allowlisted projections; hidden callback
payloads, provider chain-of-thought, credentials, private paths, and raw
exceptions stay private. Runtime Events are immutable and strictly sequenced,
with one terminal detail and no post-terminal events.

## Source and tests

| Responsibility | Full repository-root path |
| --- | --- |
| Runner and observation relay | `src/fleet_rlm/rlm/runner.py` |
| DSPy native contract and trajectory normalization | `src/fleet_rlm/rlm/dspy_contract.py` |
| Runtime Event types and sequence guard | `src/fleet_rlm/rlm/events.py` |
| Interpreter observation | `src/fleet_rlm/daytona/interpreter.py` |
| Public UI projection | `src/fleet_rlm/api/sse.py` |
| UI chunk union | `src/fleet_rlm/api/ui_stream.py` |
| Trajectory tests | `tests/unit/backend/rlm/test_trajectory_projection.py` |
| SSE tests | `tests/contracts/backend/test_ai_sdk_ui_stream.py` |
