# SSE pipeline

The SSE pipeline is the client side of the Turn stream contract: it opens the POST request, splits SSE frames, validates each chunk against the generated contract, and enforces the stream lifecycle invariants before any chunk reaches the store. Everything lives in `tools/fleet-tui/src/fleet-api-client.ts`, `tools/fleet-tui/src/sse.ts`, and `tools/fleet-tui/src/fleet-turn-stream.ts`.

## Purpose

Fleet delivers Turn evidence as an AI SDK UI v1 message stream over SSE. The pipeline has three layers: transport (`FleetApiClient`), framing and validation (`parseSSE` and `parseUIChunk`), and lifecycle enforcement (`streamFleetTurn`).

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `FleetApiClient` | `tools/fleet-tui/src/fleet-api-client.ts` | REST endpoints (sessions, turns listing, skills, settings, volume tree, artifacts) plus `streamTurn` SSE open |
| `FleetApiError` | `tools/fleet-tui/src/fleet-api-client.ts` | Carries `status`, `correlationId` from the `x-request-id` header, and `code` parsed from JSON error bodies |
| `parseSSE` | `tools/fleet-tui/src/sse.ts` | Async generator over the response body that splits frames on blank lines and joins `data:` lines |
| `parseUIChunk` | `tools/fleet-tui/src/sse.ts` | Parses one frame payload; returns `[DONE]` or a `FleetUIMessageChunk`, throwing on unknown shapes |
| `streamFleetTurn` | `tools/fleet-tui/src/fleet-turn-stream.ts` | Consumes chunks and enforces strict ordering before yielding them |

## How it works

```mermaid
sequenceDiagram
    participant RC as RunController
    participant ST as streamFleetTurn
    participant API as FleetApiClient
    participant SRV as Fleet API
    RC->>ST: message, sessionId, idempotencyKey
    ST->>API: streamTurn (POST, Idempotency-Key)
    API->>SRV: POST /api/sessions/{id}/turns
    SRV-->>API: SSE response (x-vercel-ai-ui-message-stream: v1)
    loop frames
        ST->>ST: parseSSE -> parseUIChunk -> check invariants
        ST-->>RC: FleetUIMessageChunk
    end
    ST-->>RC: generator ends after [DONE]
```

`streamTurn` in `tools/fleet-tui/src/fleet-api-client.ts` posts JSON `{ text, attachment_ids, skill_selections }` with an `idempotency-key` header, then rejects any response that is not `ok`, lacks the `x-vercel-ai-ui-message-stream: v1` header, or has an empty body. `openWithOneNetworkRetry` retries exactly once when the open fails with a status 0 `FleetApiError` (connection failure) and the signal is not aborted.

`parseSSE` reads the `ReadableStream`, decodes UTF-8 incrementally, and yields the payload of each frame by keeping only lines starting with `data:`. `parseUIChunk` returns `[DONE]` as a sentinel and otherwise JSON-parses and type-guards the value. The recognized set has 24 chunk variants of `FleetUIMessageChunk`, from `start` through `finish`, `abort`, and `error`, including evidence types such as `reasoning-delta`, `tool-input-available`, `data-rlm-code`, `data-rlm-output`, `data-artifact`, and `data-usage`. The union itself comes from `tools/fleet-tui/src/generated/openapi.ts` and is regenerated with `make api-sync`.

Ordering invariants enforced in `tools/fleet-tui/src/fleet-turn-stream.ts`:

- Exactly one `start` chunk, first; a duplicate `start` throws.
- Exactly one terminal chunk, `finish` or `abort`; any chunk after the terminal throws.
- `finish` with `finishReason: "error"` requires a preceding `error` chunk.
- Exactly one `[DONE]` marker, last; a chunk after `[DONE]` or a stream ending before `[DONE]` throws.

A violation aborts the whole Turn rather than rendering partial state. `listTurns` paginates with `after_sequence` cursors (page size 200) and raises a 502 `FleetApiError` if pagination never terminates.

## Integration points

- Server contract: [../../api/sse-stream.md](api--sse-stream) and the `FleetUIMessageChunk` schema in the root `openapi.yaml`.
- Downstream consumer: `RunController` in `tools/fleet-tui/src/tui/runner.ts` folds chunks through `LiveTurnProjector`; see [rendering.md](applications--fleet-tui--rendering).
- Cancellation: `requestCancellation` PUTs `/api/runs/{runId}/cancellation` once the `start` chunk has revealed the run id.

## Entry points for modification

- New chunk type: add the schema, rerun `make api-sync`, extend the `chunkTypes` set and the guard in `tools/fleet-tui/src/sse.ts`, then extend the projector and renderer.
- New invariant or relaxed ordering: change `streamFleetTurn` only; `tools/fleet-tui/src/tests/fleet-turn-stream.test.ts` pins the current rules.
- New REST endpoint: add a method to `FleetApiClient` using `requestJson`, which centralizes error translation into `FleetApiError`.

## Key source files

| File | Notes |
| --- | --- |
| `tools/fleet-tui/src/fleet-api-client.ts` | Transport and error translation |
| `tools/fleet-tui/src/sse.ts` | Frame splitter and chunk guard |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | Lifecycle invariants and retry |
| `tools/fleet-tui/src/generated/openapi.ts` | Generated types; do not edit |
| `tools/fleet-tui/src/tests/sse.test.ts`, `src/tests/fleet-turn-stream.test.ts` | Coverage for frames, guards, and invariants |

## Related pages

- [Fleet TUI](applications--fleet-tui)
- [Rendering](applications--fleet-tui--rendering)
- [SSE stream contract](api--sse-stream)
