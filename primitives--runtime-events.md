# Runtime events
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Runtime events are the ordered, transport-neutral record of one Turn. Three
layers matter as domain vocabulary: the canonical semantic event union in
`src/fleet_rlm/rlm/events.py` (the target every projection adapts into),
the delivery envelope in `src/fleet_rlm/rlm/events.py` (what the backend
emits), and the live SSE chunk union in `src/fleet_rlm/api/ui_stream.py`
(the wire format). The feature narrative is in
[canonical events](features--canonical-events); this page catalogs the
types.

## The 20 canonical event kinds

`src/fleet_rlm/rlm/events.py` defines the closed discriminated union
`CanonicalEvent` (`Field(discriminator="type")`) and the frozen tuple
`CANONICAL_EVENT_KINDS`:

`turn_start`, `turn_context`, `turn_status`, `turn_finish`, `turn_cancelled`,
`error`, `step_start`, `step_finish`, `reasoning`, `text`, `code`, `output`,
`tool_call`, `tool_result`, `skill`, `attachment`, `warning`, `artifact`,
`usage`, `structured_result`.

Notes on the vocabulary:

- `turn_context` is adapter-provided run identity for message scoping; it is
  explicitly not a lifecycle event.
- Dual identity: each model declares a `ClassVar` `event` (its kind string)
  and a `Literal` `type` field used as the Pydantic discriminator. The
  base class `CanonicalEventModel` is strict (`extra="forbid"`), so unknown
  fields fail validation.
- `canonical_event_from_json(payload)` validates one JSON object against the
  kind-specific model and raises on unknown `type`;
  `canonical_event_to_json(event)` serializes with top-level `None` fields
  omitted, giving a stable snake_case wire JSON used by cross-language
  fixtures. An `assert` pins `_KIND_MODELS` to `CANONICAL_EVENT_KINDS`, so the
  union and kind list cannot drift.
- Streaming parts (`reasoning`, `text`, `code`, `output`) carry an
  adapter-minted `stream_id`, a `step`, delta content with `is_delta` /
  `final` flags, and an optional `message_id`.
- `tool_call` / `tool_result` pair on `tool_call_id`; `artifact` carries the
  public `checksum_sha256`; `usage` carries `iterations`, `duration_ms`, and
  the validated usage record; `structured_result` carries `schema_id`,
  `schema_version`, and any JSON `value`.

## Delivery layer: `RuntimeEvent`

`src/fleet_rlm/rlm/events.py` is the closed transport-neutral delivery
vocabulary the backend emits. Each `RuntimeEvent` is an immutable envelope:
`schema_version = 1`, `event_id`, `run_id`, `session_id`, monotonically
increasing `sequence`, `timestamp`, and one typed `detail`. The detail union
`RuntimeEventDetail` has 23 frozen-dataclass kinds using dotted `kind`
ClassVars: `run.started`, `status`, `step.started`, `step.finished`,
`rlm.reasoning`, `rlm.code`, `rlm.output`, `tool.started`, `tool.completed`,
`tool.failed`, `skill.activated`, `skill.loaded`, `attachment.read`,
`warning`, `artifact.created`, `usage`, `structured.result`, `text.delta`,
`text.completed`, and the four terminal kinds `run.completed`, `run.failed`,
`run.cancelled`, `run.timed_out`. `EventRecorder` mints strictly increasing
sequences and raises `EventSequenceError` on any post-terminal detail; public
failure text is the closed `RunFailedMessage` literal set.

## Wire layer: SSE chunks

`src/fleet_rlm/api/ui_stream.py` defines the typed AI SDK UI v1 chunk union
(`FleetUIMessageChunk`) that `api/sse.py` projects onto SSE. It is
deliberately separate from the durable `AssistantPart` vocabulary: chunks
describe ordered live/replay frames (`start`, `start-step`, `reasoning-start`,
`text-delta`, `finish`, …), while durable parts describe one committed result.

## Adaptation into canonical events (P24)

Both wire projections adapt into the canonical union rather than downstream
code reading wire-shaped keys:

- Backend: `src/fleet_rlm/api/ui_stream.py` is the only place snake_case
  aliases, camelCase aliases, wrapper shapes, and synthesized stream ids are
  resolved; `canonical_from_live_chunk` maps each validated
  `FleetUIMessageChunk` to canonical events.
- TUI: `tools/fleet-tui/src/tui/canonical.ts` mirrors the union field-for-field
  in TypeScript (camelCase interfaces, same 20 kinds) with a
  `serializeCanonicalEvent` key map matching `canonical_event_to_json`. The
  source-agnostic reducer in `tools/fleet-tui/src/tui/turn-reducer.ts` consumes
  only this union; live SSE (`tools/fleet-tui/src/tui/live-projection.ts`) and durable reload
  (`tools/fleet-tui/src/tui/durable-projection.ts`) adapt into it on both sides.

## Integration points

- Emission ordering and stream settlement: [turn pipeline](systems--turn-pipeline).
- SSE framing and the public projection: [TUI SSE pipeline](applications--fleet-tui--sse-pipeline)
  and [canonical events feature](features--canonical-events).
- Durable restatement of finished turns reuses the `AssistantPart` vocabulary
  in [sessions and turns](primitives--sessions-and-turns), adapted into the same union.

## Entry points for modification

- New semantic kind: add a model to `src/fleet_rlm/rlm/events.py`, extend
  `CanonicalEvent` and `CANONICAL_EVENT_KINDS`, then mirror the interface and
  serializer map in `tools/fleet-tui/src/tui/canonical.ts` and handle it in the
  TUI reducer. Cross-language fixtures compare `canonical_event_to_json`
  output with `serializeCanonicalEvent` output.
- New delivery detail: extend `RuntimeEventDetail` in
  `src/fleet_rlm/rlm/events.py`; terminal kinds must join
  `TERMINAL_DETAIL_TYPES`.
- Never add compat casing inside the canonical vocabulary; adapters own it.

## Key source files

| File | Role |
|------|------|
| `src/fleet_rlm/rlm/events.py` | Canonical 20-kind union + JSON codec |
| `src/fleet_rlm/rlm/events.py` | Delivery envelope, detail union, recorder |
| `src/fleet_rlm/api/ui_stream.py` | Live SSE chunk union |
| `src/fleet_rlm/api/ui_stream.py` | Sole wire-to-canonical adapter |
| `tools/fleet-tui/src/tui/canonical.ts` | TUI mirror + serializer |
