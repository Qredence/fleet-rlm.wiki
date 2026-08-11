# Run preparation
Active contributors: Zachary BENSALEM

Run preparation is the prepare-before-stream boundary. A Run is not handed to
the execution stream until the environment, staged Attachments, host
capabilities, bounded context, and cleanup ownership have all been assembled.
This keeps late provider or authorization failures from appearing as malformed
HTTP responses after a stream has already promised execution.

Source of truth:
`src/fleet_rlm/chat/run_preparation.py`.
Shared capability construction is in
`src/fleet_rlm/chat/capability_preparation.py`.
Daytona wiring supplies the concrete environment through
`src/fleet_rlm/daytona/run_environment.py`.

## Ordered preparation

`DefaultRunPreparer.prepare()` receives a claimed Run and one absolute
deadline. Its order is intentional:

```mermaid
flowchart TD
    A["Probe cancellation"] --> B["Acquire RunEnvironment"]
    B --> C["Stage authorized Attachments"]
    C --> D["Resolve host capabilities"]
    D --> E["Probe cancellation again"]
    E --> F["Check deadline"]
    F --> G["Build bounded SessionView"]
    G --> H["Return PreparedRun"]
    B -. failure .-> R["Reverse rollback"]
    C -. failure .-> R
    D -. failure .-> R
    E -. failure .-> R
```

1. **Initial cancellation probe.** A cancelled Run stops before provider
   acquisition. Database, filesystem, and SQLAlchemy failures while reading
   cancellation state become `RunPreparationUnavailableError`.
2. **Environment acquisition.** The provider returns an interpreter (or
   `None` in a private composition), Attachment and Artifact sinks, an
   environment release callback, and optional result-snapshot and child-runtime
   capabilities. Daytona acquisition is deadline-bound and owns the Interpreter
   Lease until `PreparedRun.aclose()`.
3. **Attachment staging.** `RunAttachmentPreparer.prepare_run()` authorizes
   Attachment IDs against the claimed User/Workspace, verifies metadata and
   bytes, and stages each selected Attachment into the Run-private sink.
4. **Capability preparation.** The capability factory resolves exact Skill
   selections, creates history and Skill Tools, configures Workspace/Memory
   Tools when available, and returns a `PreparedCapabilities` object with an
   immutable `RLMExecutionSpec`.
5. **Post-capability probes.** Cancellation and deadline are checked again
   before any execution context is returned.
6. **Context assembly.** `RLMExecutionContext` combines Run identity,
   bounded SessionView, model/options, interpreter, cancellation probe,
   deadline, capabilities, and recursive-child policy.

Capability preparation is polled in short intervals so cancellation and the
absolute deadline can interrupt a slow capability provider. The task is
cancelled and awaited before the preparation error is raised.

## Context supplied to the native RLM

Every Signature receives the request plus bounded metadata:

| Context field | Source and bound |
| --- | --- |
| Request text | `TurnInput.text`, validated before the pipeline |
| Session context | `build_session_context_manifest()` with Session ID, checkpoint version, message count, and at most six recent previews of 320 characters |
| Attachments | Authorized `PreparedAttachment` metadata; full bytes remain behind `read_attachment` |
| Attachment context | Optional validated sandbox paths under the configured mount root |
| Skill cards | Resolved bounded cards; full Skill bodies/resources load progressively |
| Preparation notices | Safe metadata such as unavailable Skills |
| Workspace Memory digest | Defensive UTF-8 tail bounded to `WORKSPACE_MEMORY_INJECTION_TAIL_BYTES` (4 KiB) |

Older committed messages are not copied wholesale into the model input. The
Session-scoped `read_session_history` Tool provides bounded retrieval when the
RLM needs more history. Workspace Memory is immediate Workspace state and is
injected as a bounded digest; it is not Session History and is not a Turn
Commit.

`AttachmentContextCapsule` validates that staged paths stay beneath the
environment's configured context mount. A path outside that mount fails closed
and triggers complete resource rollback.

## Host-owned Tools and capabilities

Skill Markdown never registers executable host Tools. Preparation composes
trusted host-owned `dspy.Tool` objects into `RLMExecutionSpec`, together with
allowlisted `ToolEventView` definitions.

The live Daytona preparation test certifies this core surface:

| Tool group | Tool names |
| --- | --- |
| History and Attachments | `read_session_history`, `read_attachment` |
| Skills | `load_skill`, `read_skill_resource` |
| Artifacts | `create_artifact`, `publish_workspace_artifact` |
| Session Workspace | `list_workspace_files`, `stat_workspace_file`, `read_workspace_text`, `write_workspace_text`, `append_workspace_text`, `edit_workspace_text`, `delete_workspace_path` |
| Projects | `list_project_files`, `stat_project_file`, `read_project_text`, `write_project_text`, `edit_project_text`, `delete_project_path` |
| Workspace Memory | `read_workspace_memory`, `remember`, `list_memories`, `search_memories`, `edit_memory`, `forget`, `update_workspace_memory` |
| Network | `fetch_url` |

The exact set depends on the selected runtime capabilities. Private
deterministic composition can expose an unavailable Workspace capability, while
the public Daytona composition owns the Volume gateway and result sinks.
Tool views project bounded metadata only. A Tool without a declared view
exposes identity/status and a fixed failure message, never raw arguments,
results, provider paths, or credentials.

The resolved Skill set is checked against the immutable catalog. HTTP input can
select only exact Skill identity/version pairs, and at most one selected Skill
can provide a validated custom DSPy Signature. Selected Skills are preloaded;
unselected Skill bodies and resources remain progressive.

## Resource ownership and rollback

`PreparedRun` owns a `_PreparedRunResources` bundle with an idempotent close
lock. On normal close it runs cleanups in reverse acquisition order:

1. remove staged Attachment bytes;
2. close host capabilities;
3. release the Run environment and Interpreter Lease.

If staging, capability construction, capsule validation, cancellation, timeout,
or a provider operation fails, preparation shields the same reverse cleanup
before re-raising. It removes only Run-private staged bytes. Session Workspace
files, Projects, Workspace Memory, and other immediate Volume state are not
rolled back because they are not preparation-owned staging.

This distinction matters for Daytona: replacing a Sandbox can discard Python
globals and still remount the Workspace Volume. Preparation therefore owns the
fresh interpreter lease, while Volume state is owned by its file/memory
gateways.

## Error boundary

| Condition | Preparation result | Public stream behavior |
| --- | --- | --- |
| Cancellation before or during preparation | `RunPreparationCancelledError` | Typed abort/settlement; no RLM execution |
| Deadline exceeded | `RunPreparationTimeoutError` | `Turn preparation timed out` |
| Provider/database/capability unavailable | `RunPreparationUnavailableError` | `Turn is unavailable`; raw cause is logged only as sanitized metadata |
| Invalid Attachment, Skill, or mount path | Validation/integrity error | Safe preparation failure and complete rollback |
| Claim heartbeat lost | Coordinator revokes claim and fences provider work | Safe unavailable failure; replacement waits for cleanup |

The route converts these failures into stream-safe AI SDK UI chunks after the
preparation prelude. Provider secrets, raw exception text, stack traces, and
Daytona internals never cross the API boundary.

## Live, durable, and private state

| State | Classification | Lifetime |
| --- | --- | --- |
| `PreparedRun`, interpreter globals, cancellation task | Private | One Run; released by `PreparedRun.aclose()` |
| Staged Attachment bytes | Private Run derivative | Until success cleanup or failure rollback |
| `SessionView` and `RLMExecutionSpec` | Private bounded execution input | One native RLM invocation |
| Attachment catalog metadata | Durable | Workspace-owned and referenced by the Turn |
| Session Workspace and Workspace Memory writes | Immediate durable Volume state | Survive failed Runs and Sandbox replacement |
| Skill cards and Tool event views | Live bounded projection | Reconstructed for each Run |

## Focused tests

| Behavior | Test path |
| --- | --- |
| Validation order, context bounds, and reverse cleanup | `tests/unit/backend/test_turn_preparation.py` |
| Database and cancellation probe failures | `tests/unit/backend/test_turn_preparation_database_failures.py` |
| Stream prelude and disconnect cancellation | `tests/unit/backend/test_turn_preparation.py` |
| Safe preparation diagnostics | `tests/contracts/backend/test_turn_preparation_diagnostics.py` |
| Daytona tools, memory digest, snapshots, and attachment cleanup | `tests/unit/backend/test_live_turn_preparation.py` |
