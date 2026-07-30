# MLflow tracing

MLflow tracing is optional, fail-soft engineering observability for live Turns. It is controlled per profile and never gates product behavior: if tracing is misconfigured or unreachable, the Turn still runs and its evidence still streams.

## What gets traced

When the selected profile enables tracing, each live Turn opens one `fleet_turn` root span in the tracing backend. Instrumentation lives under `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/`. Product evidence remains the RuntimeEvent stream over SSE into the TUI; tracing is a parallel engineering view, not a data source for the app.

## traceId visibility

Policy may expose the span's `traceId` back to operators on surfaces that already exist:

- `messageMetadata` on the SSE start and finish frames of a Turn
- the TUI status line
- durable assistant UI metadata stored with the committed Turn

No new stream or endpoint is created for tracing.

## Enabling per profile

Tracing is a profile-level knob in `config/fleet.toml`; each profile decides whether tracing is on and which backend it targets. Two targets are supported:

- **Local MLflow.** A tracking server at `http://127.0.0.1:5001` with the experiment `fleet-rlm`. Good for development.
- **Databricks managed MLflow.** `tracking_uri="databricks"` with authentication through `DATABRICKS_HOST` and `DATABRICKS_TOKEN` (or databricks-cli). The tracking target goes through Lakebase environment indirection so no endpoint or token is written into the TOML file.

Because profiles are selected only by `[config] default_profile`, flipping tracing on or off means editing the TOML (or using the loopback settings API) and restarting the backend.

## Fail-soft guarantee

Tracing failures are swallowed. A bad tracking URI, an expired Databricks token, or an unreachable server logs and disables tracing for the process; Turns, SSE projection, and Turn Commit are unaffected. `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/validate_mlflow_tracing.py` is a standalone check that verifies a tracing setup end to end before you rely on it.

## Related pages

- [Observability internals](systems--observability)
- [How to monitor](how-to-monitor)
- [Profiles and policy](features--profiles-and-policy)
