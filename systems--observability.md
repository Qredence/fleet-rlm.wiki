# Observability and failure diagnostics
Active contributors: Zachary BENSALEM

Fleet has two deliberately separate evidence paths:

* **Product path:** Runtime Events are projected to AI SDK UI v1 SSE chunks and
  rendered by the pi-tui operator timeline. This is the authoritative live
  reasoning, code, output, Tool, and terminal evidence.
* **Opt-in engineering path:** Databricks or local MLflow records bounded
  lifecycle metadata and DSPy spans. MLflow is never the product replay source
  and trace export cannot change a Turn outcome.

## MLflow lifecycle

```mermaid
stateDiagram-v2
    [*] --> inactive
    inactive --> starting: lifespan start
    starting --> active: configure succeeds
    starting --> unavailable: disabled, missing, or setup failure
    active --> closed: lifespan shutdown + flush
    unavailable --> closed: lifespan shutdown
```

`src/fleet_rlm/observability/mlflow_runtime.py`
owns one app lifespan's state. `tracing.py` configures the selected URI and
experiment, installs DSPy autologging, and flushes asynchronous export.
`turn_tracing.py` opens one `fleet_turn` root span per live Turn when the
runtime is active and adds bounded nested preparation/execution/settlement
phases. A trace setup or close failure is logged and suppressed.

The root span carries a local-safe user marker, Session/Run correlation tags,
application version, bounded request/response previews, and terminal status.
Runtime Events are not copied into one span per event: the SSE/TUI path already
owns that high-volume evidence. Standard DSPy module/LM/Tool spans and explicit
Turn phases provide engineering observability without duplicating the product
stream.

## Sanitization boundary

Before export, `_sanitize_mlflow_span`:

- redacts credential-like keys (`token`, `api_key`, `authorization`, `password`,
  `secret`, and suffix variants);
- bounds readable strings to the selected content limit (256–50,000 characters,
  default 10,000);
- limits mappings and sequences to 50 entries and nested depth to 8;
- preserves bounded readable prompts, responses, and operational metadata; and
- replaces unsupported objects with their type name.

Databricks authentication follows SDK conventions (`DATABRICKS_HOST` and
`DATABRICKS_TOKEN`, or the Databricks CLI). Fleet only bridges values from the
already loaded dotenv map when no process export exists. It does not place
provider credentials into Turn requests, SSE chunks, receipts, or public
errors.

Trace ID exposure is policy-controlled. When enabled, the current `fleet_turn`
identity may appear as optional `messageMetadata.traceId` on existing `start`
and `finish` SSE chunks. It is not a new Runtime Event and never carries
credentials or a tracking URL.

## Failure diagnostics

`failure_diagnostics.py` converts preparation and provider failures into a
bounded `FailureDiagnostic` with:

| Field | Meaning |
| --- | --- |
| `cause_type` | Closed provider/adapter/child/exception category |
| `provider_status_category` | `none`, 4xx, 5xx, or another bounded status class |
| `message` | Sanitized provider message only when the error category allows it |

Adapter parse failures become `LM response unparseable by <adapter>`.
Daytona/provider errors use the provider classifier and sanitized message;
unknown failures expose only the exception class in logs and a closed public
message such as `Turn is unavailable`. Timeouts and cancellation are classified
separately for internal metadata. Correlation IDs are logged for operators, not
returned as raw exception details.

The public stream remains typed: preparation failures yield an SSE `error`,
then `finish` with `finishReason = "error"`, followed by `[DONE]`. Private
provider URLs, filesystem paths, prompts, generated code, credentials, stack
traces, and raw exception strings are excluded.

## Operator diagnosis

1. Check the structured application log and correlation ID.
2. Check the selected TOML profile and its named environment references.
3. Check `MLflowRuntimeState`; `unavailable` is a valid fail-soft state.
4. For a Run failure, inspect the bounded failure code and claim state through
   the Session/Run APIs or database operator tooling.
5. Treat Runtime Events/SSE/TUI as product evidence; use MLflow to correlate
   phases, model calls, usage, and failure categories.

## Source map

| Concern | Full path |
| --- | --- |
| MLflow configuration and sanitization | `src/fleet_rlm/observability/tracing.py` |
| Lifespan state and flush | `src/fleet_rlm/observability/mlflow_runtime.py` |
| Per-Turn root/phase spans | `src/fleet_rlm/observability/turn_tracing.py` |
| Public-safe diagnostics | `src/fleet_rlm/observability/failure_diagnostics.py` |
| Public error projection tests | `tests/contracts/backend/test_turn_preparation_diagnostics.py` |
| MLflow lifecycle tests | `tests/contracts/backend/test_mlflow_lifespan.py` |

See [MLflow tracing](features--mlflow-tracing), [How to monitor](how-to-monitor),
and [configuration](systems--configuration).
