# Canonical events

Active contributors: Zachary BENSALEM

## Purpose

Before P24 (`feat(events)`, PR #463), the live SSE stream and the durable-reload
path each shipped their own wire shapes, and casing or wrapper compatibility
leaked into downstream rendering code. P24 introduced one closed canonical
semantic event vocabulary, defined in `src/fleet_rlm/events/canonical.py`, that
every Turn-flow consumer shares. Both wire projections (live SSE chunks and
durable reload parts) adapt INTO that vocabulary, and the adaptation, with all
of its snake_case/camelCase aliases and envelope shapes, exists only in the
adapters.

## How it works

The vocabulary is a closed, discriminated set of 20 event kinds, enumerated in
`CANONICAL_EVENT_KINDS` in `src/fleet_rlm/events/canonical.py`:

- Run and Turn lifecycle: `turn_start`, `turn_status`, `turn_finish`,
  `turn_cancelled`, `error`, plus the adapter-provided `turn_context`
  (run identity for message scoping, not a lifecycle edge).
- Steps: `step_start`, `step_finish`.
- Streamed content: `reasoning`, `text`, `code`, `output`.
- Tool and Skill lifecycle: `tool_call`, `tool_result`, `skill`.
- Side facts: `attachment`, `warning`, `artifact`, `usage`,
  `structured_result`.

Every kind is a strict Pydantic model built on `CanonicalEventModel`
(`extra="forbid"`), so unknown fields are rejected at the adapter boundary
rather than silently ignored downstream.
`src/fleet_rlm/events/canonical.py` also provides
`canonical_event_from_json` and `canonical_event_to_json` for strict
round-tripping with top-level `None` values omitted.

The module self-checks closure: an `assert` over the kind set guarantees the
discriminated union `CanonicalEvent`, the `CANONICAL_EVENT_KINDS` tuple, and
the model registry never drift apart.

```mermaid
graph LR
    SSE[Live SSE chunks<br/>FleetUIMessageChunk] --> UA[canonical_from_live_chunk<br/>api/canonical_wire.py]
    DUR[Durable Assistants parts<br/>session reload] --> DA[Durable adapter<br/>durable-adapter.ts]
    UA --> CE[CanonicalEvent union]
    DA --> CE
    CE --> TR[TurnEventReducer<br/>tui/turn-reducer.ts]
    TR --> STORE[TUI store.dispatch]
```

## Integration points

- Backend: `src/fleet_rlm/api/canonical_wire.py` is the only module allowed to
  resolve wire-format compatibility (snake_case aliases, camelCase keys like
  `traceId`, wrapper shapes, synthesized stream ids). Downstream code never
  re-reads a wire-shaped key.
- TUI: `tools/fleet-tui/src/tui/canonical.ts` mirrors the 20-kind vocabulary as
  TypeScript types; `tools/fleet-tui/src/tui/live-adapter.ts` and
  `tools/fleet-tui/src/tui/durable-adapter.ts` adapt live SSE and durable
  reload into it; `tools/fleet-tui/src/tui/turn-reducer.ts`
  (`TurnEventReducer`) is the single source-agnostic reducer where fold state
  (delta accumulation, text-to-result replacement, tool call pairing,
  occurrence dedupe, execution summary) lives exactly once. It does not know
  which wire format produced an event.
- What was removed: duplicated per-source folding logic in the live and durable
  projection paths, and scattered wire-shape handling below the adapter seam.
  `dspy.RLM(verbose=…)` remains host-logger-only and unaffected.

## Key source files

| Path | Role |
|------|------|
| `src/fleet_rlm/events/canonical.py` | Closed 20-kind canonical event schema, strict validation, JSON round-trip |
| `src/fleet_rlm/api/canonical_wire.py` | Sole backend adapter from each stable wire format into canonical events |
| `tools/fleet-tui/src/tui/canonical.ts` | TUI TypeScript mirror of the vocabulary |
| `tools/fleet-tui/src/tui/live-adapter.ts` | Live SSE chunk → canonical adapter |
| `tools/fleet-tui/src/tui/durable-adapter.ts` | Durable reload parts → canonical adapter |
| `tools/fleet-tui/src/tui/turn-reducer.ts` | Single source-agnostic canonical → store-event reducer |

## Related pages

- [Runtime events](primitives--runtime-events) — the transport-neutral
  event vocabulary upstream of SSE.
- [SSE pipeline](applications--fleet-tui--sse-pipeline) — framing,
  validation, and stream lifecycle that feed the live adapter.
