# Monitoring

Active contributors: Zachary Bensalem

Fleet RLM Lite has no dedicated monitoring subsystem. Operators observe it through
four separate channels: process logs, MLflow traces, host-recorded Turn counters,
and the SSE activity stream. Each channel answers a different question and none of
them is a substitute for the others.

## Purpose

This section explains what Fleet emits today, where it goes, and how to read it.
Start with the channel that matches the question:

| Question | Channel | Page |
| --- | --- | --- |
| Did the process crash or refuse a request? | Process logs | [Logging](how-to-monitor--logging) |
| What happened inside one Turn, step by step? | MLflow traces | [Tracing](how-to-monitor--tracing) |
| How much budget did a Turn spend, and how many errors did it hit? | Turn counters | [Metrics](how-to-monitor--metrics) |
| Is the client receiving progress right now? | SSE activity events | [Metrics](how-to-monitor--metrics) and [Tracing](how-to-monitor--tracing) |

## What exists

```mermaid
graph LR
    Turn["engine/turn.py<br/>one Turn"] --> Log["Python logging<br/>logger per module"]
    Turn --> Trace["MLflow trace<br/>fleet_turn root span"]
    Turn --> Counters["Host counters<br/>lm_calls, sandbox_errors,<br/>submit_rejections, budget_breakdown"]
    Turn --> SSE["SSE events<br/>lm, module, tool, repl_code,<br/>budget_update, turn_complete"]
    Log --> ServerLog[".fleet/logs/server.log<br/>under fleet cli"]
    Trace --> LocalMLflow["Local MLflow<br/>http port 5001"]
    Trace --> Databricks["Databricks Unity Catalog<br/>trace tables"]
    Counters --> Persisted["Postgres Turn record<br/>and turn_complete event"]
```

- **Structured logs.** Modules use `logging.getLogger(__name__)`. The messages
  are short operator notes with exception type names, not a JSON log schema. See
  [Logging](how-to-monitor--logging).
- **MLflow traces.** Every Turn opens a `fleet_turn` root span and nests
  preparation, sandbox, commit, and child lifecycle spans below it. DSPy autolog
  adds LM and module spans. See [Tracing](how-to-monitor--tracing).
- **Host-recorded counters.** The sandbox manager owns the shared budget and
  error counters for the whole agent tree. They appear in events, persisted Turn
  records, and trace outputs. See [Metrics](how-to-monitor--metrics).
- **SSE activity.** `src/fleet_rlm/api/events.py` wraps every event in a numbered
  version 1 envelope with `session_id`, `turn_id`, `seq`, and `timestamp`. The
  terminal client renders these as Turn activity.

The `/health` route in `src/fleet_rlm/api/app.py` reports the process version and
the MLflow destination identity. It is a readiness check, not a metrics feed.

## What does not exist

There is no Prometheus endpoint, no OpenTelemetry exporter configured by Fleet,
no StatsD or other metrics client, no health alerting, and no paging or
notification stack. A scan of `src/fleet_rlm/` finds no `/metrics` route, no
`prometheus` dependency, and no alert rules. The only alert string in the tree is
synthetic text in the benchmark generator at `src/fleet_rlm/optimize/benchmarks.py`
and a release-check transition field in `src/fleet_rlm/release_checks.py`, neither
of which is monitoring.

Operational consequences:

- Nothing pushes a signal when a Turn fails, a sandbox dies, or budget is
  exhausted. An operator has to read the log, the trace, or the client stream.
- There is no time-series history beyond whatever MLflow stores. Counters are
  per Turn and then discarded from memory.
- Capacity, latency, and error-rate dashboards do not exist in this repository.
  If a deployment needs them, they must be built outside Fleet from MLflow queries
  or the process log.

Use the process log for startup failures, MLflow for per-Turn investigation, and
the client footer or `/budget` style views for live spend. Treat the absence of an
alert as silence, not as proof of health.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability.py` | Redaction helpers and MLflow experiment setup |
| `src/fleet_rlm/lm_usage.py` | Numeric LM usage capture and span annotation |
| `src/fleet_rlm/engine/turn.py` | Root `fleet_turn` span and Turn event stream |
| `src/fleet_rlm/sandbox/manager.py` | Shared counters and lifecycle spans |
| `src/fleet_rlm/api/events.py` | SSE callback and envelope |
| `src/fleet_rlm/launcher.py` | Log file destinations for managed processes |
| `config/fleet.toml` | MLflow destinations and runtime limits |

## Related

- [Architecture overview](overview--architecture)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Observability and traces](features--observability-and-traces)
- [Deployment](deployment)
- [Security](security)
- [Debugging](how-to-contribute--debugging)
