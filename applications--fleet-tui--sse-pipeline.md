# Fleet TUI SSE pipeline
Active contributors: Zachary BENSALEM

Fleet TUI has one client protocol: the backend's AI SDK UI v1 HTTP/SSE
stream. The client implementation is intentionally split into HTTP
translation, SSE framing, generated-shape validation, and lifecycle
validation. It does not define a second terminal-only wire protocol.

See [Fleet TUI](applications--fleet-tui), the [API SSE
contract](api--sse-stream), and [native
streaming](features--native-streaming).

## HTTP client boundary

`tools/fleet-tui/src/fleet-api-client.ts`
wraps the public API with typed aliases from generated OpenAPI:

| Operation | Endpoint |
| --- | --- |
| Create/get/list/patch Sessions | `/api/sessions`, `/api/sessions/{session_id}` |
| List committed Turns | `/api/sessions/{session_id}/turns` |
| Stream a Turn | `POST /api/sessions/{session_id}/turns` |
| Request cancellation | `PUT /api/runs/{run_id}/cancellation` |
| Discover Skills | `GET /api/skills` |
| Read/update local policy | `GET/PATCH /api/settings` |
| List Workspace Volume | `GET /api/volume/tree` |
| Download Artifact content | `GET /api/artifacts/{artifact_id}/content` |

Turn submission sends JSON text, an empty Attachment ID list, exact Skill
selections, and an `idempotency-key` header. `streamTurn()` rejects a
non-success response, a missing `x-vercel-ai-ui-message-stream: v1` header,
or an empty response body before the stream is consumed.

JSON failures become `FleetApiError` with HTTP status, optional
`x-request-id` correlation ID, and public code/message fields when supplied by
the API. Connection failures are translated into a local error that points to
the backend startup command. The client does not print credentials or raw
provider internals.

## Framing and generated contract validation

`tools/fleet-tui/src/sse.ts`
reads a `ReadableStream<Uint8Array>` with a `TextDecoder`, buffers across
network chunks, recognizes blank-line-delimited SSE frames with either LF or
CRLF, and joins all `data:` lines in a frame. On a clean end it also checks a
trimmed trailing buffer. If the reader ends early, the generator cancels the
reader before releasing its lock.

Each frame payload is parsed as either JSON or the literal `[DONE]`. JSON must
be a member of the generated
`FleetUIMessageChunk` union. The validator checks:

- known chunk `type`;
- required identifiers and fields for start, text, reasoning, Tool, finish,
  abort, and error chunks;
- typed data payload fields for status, Skill, RLM code/output, Attachment,
  warning, Artifact, usage, and structured Result chunks;
- required alternatives such as snake_case/camelCase identifier pairs.

The generated tables in
`tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts`
come from `openapi.yaml`; the generated OpenAPI TypeScript contract is
`tools/fleet-tui/src/generated/openapi.ts`.
Neither file is hand-edited. Shape changes belong in the backend UI models and
projectors, then `make api-sync` regenerates the client contract and
validation tables.

The client validator is deliberately the strictest consumer. A malformed
payload throws `Fleet API returned an invalid AI SDK UI stream chunk` while
the stream is in flight rather than allowing an untyped renderer failure.
`tests/stream-fixture.test.ts` locks the backend golden stream against this
same parser and ordering grammar.

## Strict lifecycle grammar

`tools/fleet-tui/src/fleet-turn-stream.ts`
applies `StreamLifecycle` after shape validation and before yielding a chunk to
the projector. The normal lifecycle is:

```text
data-status* -> start -> (steps, evidence)* -> finish -> [DONE]
```

Preparation heartbeats (`data-status`) may precede `start`. A claim or
preparation failure may legally be startless, but only as an error/abort
terminal path. The lifecycle enforces:

- at most one `start`;
- no ordinary content before `start`;
- balanced `start-step` / `finish-step`;
- each reasoning and text stream starts once, receives deltas only while open,
  and ends once;
- each Tool call begins once and ends with exactly one output or error;
- one error chunk at most;
- `finish:error` requires an earlier error chunk;
- one terminal (`finish` or `abort`);
- no chunks after the terminal;
- `[DONE]` is present, unique, and last;
- clean `finish:stop` has no unclosed steps, reasoning streams, text streams,
  or Tool calls.

An abort or error path can finish with less evidence than a clean stop. The
parser still requires the terminal marker sequence, while allowing the
backend's startless failure contract.

## Retry and cancellation

`openWithOneNetworkRetry()` retries exactly once when the initial network
request fails with status `0`, unless the caller's `AbortSignal` is already
aborted. It does not retry HTTP errors or arbitrary stream failures, and it
reuses the same idempotency key so a retry cannot create a second logical
Turn.

Once response headers commit, the Run is live. The client reads
`X-Fleet-Run-ID` before the first chunk so the controller can request durable
cancellation even if the stream is cut before `start`. The `start.messageId`
later replaces that fallback ID as authoritative.

`RunController` aborts the local fetch signal and separately issues the
backend cancellation request once it has a Run ID. Cancellation request
failures are swallowed locally because the operator's stream and final local
state must still settle. A stream interrupted after opening is reported as
recoverable with `/resume`; the original prompt is not replayed.

## Source and validation map

| Concern | Full repository-root path |
| --- | --- |
| HTTP/API operations and `FleetApiError` | `tools/fleet-tui/src/fleet-api-client.ts` |
| SSE framing and payload parsing | `tools/fleet-tui/src/sse.ts` |
| Strict lifecycle and one network retry | `tools/fleet-tui/src/fleet-turn-stream.ts` |
| Generated OpenAPI types | `tools/fleet-tui/src/generated/openapi.ts` |
| Generated chunk validation tables | `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` |
| Controller-level cancellation | `tools/fleet-tui/src/tui/runner.ts` |
| Stream fixture and parser tests | `tools/fleet-tui/src/tests/stream-fixture.test.ts`, `tools/fleet-tui/src/tests/sse.test.ts`, `tools/fleet-tui/src/tests/fleet-turn-stream.test.ts` |

## Related pages

- [Backend SSE contract](api--sse-stream)
- [Rendering and state projection](applications--fleet-tui--rendering)
- [Turn coordination](systems--turn-pipeline--coordination)
- [Idempotency and cancellation](features--idempotency-cancellation)
