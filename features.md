# Features

Fleet RLM gives operators a small set of durable capabilities: start a Session, submit one Turn at a time, attach files, watch streamed evidence, and download verified Artifacts. This index links to each operator-facing feature page.

## Execution

- [Turn execution](features--turn-execution), what happens between submitting a Turn and the terminal stream event.
- [Idempotency and cancellation](features--idempotency-cancellation), how Turns are replayed instead of duplicated, and how a running Turn is cancelled.

## Inputs and outputs

- [Attachments](features--attachments), uploading files before a Turn and how each Run Environment exposes them.
- [Artifact publication](features--artifacts-publication), how Run output becomes a committed, verifiable download.

## Session resources

- [Workspace files and memory](features--workspace-files-memory), the Daytona Session Workspace and append-only memory store.
- [Skills progressive disclosure](features--skills-progressive-disclosure), selecting up to four exact Skills from the bundled catalog.
- [Profiles and policy](features--profiles-and-policy), how the selected TOML profile controls models, limits, and tracing.
- [MLflow tracing](features--mlflow-tracing), optional fail-soft Databricks observability.

## Where operators see this

The maintained client is the pi-tui terminal, covered in [fleet-tui](applications--fleet-tui). The wire contract for everything on these pages lives in [REST endpoints](api--rest-endpoints) and [SSE stream](api--sse-stream).
