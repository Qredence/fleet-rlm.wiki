# Sessions and turns
Active contributors: Zachary BENSALEM

## Purpose

A **Session** is the durable conversation namespace inside a Workspace. A
**Turn** is one user message processed to a terminal outcome. The pair
separates ordered, replayable conversation history from the transient Run that
attempts to produce it.

## Domain values

- `SessionRecord` identifies the User and Workspace, carries title/status, and
  tracks a monotonic checkpoint version.
- `TurnInput` is the versioned input envelope: non-blank text, up to 32 unique
  Attachment IDs, and up to four unique version-pinned Skill selections.
- `SessionHistory` contains ordered user/assistant messages. Full history stays
  host-side; each Run receives only a bounded context projection.
- `CommittedTurn` is the canonical durable assistant aggregate. It is the only
  replay source and is distinct from live SSE chunks.
- `SequenceCursor` is an append-only sequence cursor, not an offset. History
  pagination advances by actual Turn sequence.

## Invariants

1. Session and Turn access is checked against the deterministic User and
   Workspace scope.
2. Turn input is canonicalized as versioned JSON and bound to a SHA-256
   fingerprint for idempotency and replay.
3. A successful Turn must commit atomically with its Session checkpoint.
   Failed, cancelled, timed-out, or settlement-failed Runs do not append a
   successful assistant result.
4. A Committed Turn has strict, ordered Assistant Parts: execution evidence,
   Artifacts, usage, optional structured result, and exactly one final text
   part.
5. Cancellation is an authorized action against a specific Run. After
   settlement, its bounded tombstone may remain in committed history, but it
   is not a successful answer.
6. History reads use bounded projections; the fixed aggregate message budget
   prevents an unbounded replay payload.

## Key abstractions and source files

| Abstraction | Source | Responsibility |
| --- | --- | --- |
| `TurnInput`, `SessionHistory`, records | `src/fleet_rlm/sessions/models.py` | Immutable conversation values and canonical input fingerprint |
| `CommittedTurn` and codec | `src/fleet_rlm/sessions/committed_turn.py` | Strict durable assistant aggregate |
| Session catalog and cursors | `src/fleet_rlm/sessions/catalog.py` | Ownership-aware listing and sequence pagination contracts |
| Turn coordination | `src/fleet_rlm/chat/turn_coordinator.py` | Stream ordering, replay, heartbeats, and cleanup |
| History projection | `src/fleet_rlm/sessions/history_tools.py` | Bounded host-mediated history reads |
| Session persistence | `src/fleet_rlm/persistence/repositories/session_catalog.py` | SQL Session and history catalog |
| Durable Turn persistence | `src/fleet_rlm/persistence/repositories/turns.py` | Turn rows and committed payloads |

## Related pages

- [Turn pipeline](systems--turn-pipeline)
- [Session history system](systems--sessions-history)
- [Turn execution](features--turn-execution)
- [Idempotency and cancellation](features--idempotency-cancellation)
- [Native streaming](features--native-streaming)
