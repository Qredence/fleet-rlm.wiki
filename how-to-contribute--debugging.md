# Debugging
Active contributors: Zachary BENSALEM

Where to look when a change fails, the common failure modes, and the diagnostic scripts. Start with the test and coverage expectations in [Testing](how-to-contribute--testing) and the command surface in [Tooling](how-to-contribute--tooling).

## Purpose

Reduce diagnosis time by pointing at the supervised logs, the opt-in provider probe, the known failure modes (profile mismatch, lease admission, no-progress stops, SSE contract violations, api-check drift), and the scripts that automate inspection.

## How it works

The supervised backend writes its output under `.fleet_rlm/logs/` (`latest.log`, and `mlflow-latest.log` for MLflow tracing). The CLI supervises Daytona plus the pi-tui client and stops the backend when pi-tui exits. Errors fail closed: public messages are closed, raw `str(exc)` and stack traces never reach API clients, and credentials and Daytona/provider internals are never exposed.

`fleet doctor daytona` is the opt-in disposable provider/mount probe. Run it before diagnosing a Turn to verify the provider and workspace mount in isolation, separate from the runtime.

## Common failure modes

- **Profile mismatch**: the selected TOML profile in `config/fleet.toml` must supply the endpoints and secrets the runtime needs. A mismatch fails before runtime services start. `scripts/generate_profile_matrix.py` lists the required provider values per profile.
- **Lease admission**: sandbox or lease admission failures surface as closed provider errors. Verify the Daytona key and snapshot before deep-diving; `fleet doctor daytona` and `scripts/daytona_snapshot.py` check the immutable snapshot contract.
- **No-progress stops**: the interpreter returns bounded corrective feedback on recoverable mistakes. A second consecutive identical no-progress repeat raises `RunNoProgressError` and terminates the Turn. `1a9c7665f` (host history) bounded this repair path.
- **SSE contract violations**: the client enforces strict stream lifecycle; check `tools/fleet-tui/src/turn/fleet-turn-stream.ts` and `sse.ts`. The stream fixture must stay current; verify with `make stream-check`.
- **api-check drift**: generated contracts must match the backend. If `openapi.yaml` or `tools/fleet-tui/src/generated/openapi.ts` drift, `make api-check` fails; run `make api-sync` to regenerate, never hand-edit the generated files.
- **Coverage floor**: `make test-daytona-cov` fails below 75% and prints missing lines in `.scratch/coverage/daytona.xml`.

## Diagnostic scripts

| Script | Purpose |
| --- | --- |
| `scripts/deployment_observability.py` | deployment and observability diagnostics |
| `scripts/check_docs_quality.py` | docs quality checks (runs under `make check-docs`) |
| `scripts/check_harness_engineering.py` | harness engineering checks |
| `scripts/validate_mlflow_tracing.py` | validates fail-soft MLflow tracing |
| `scripts/daytona_snapshot.py` | create/check the immutable Daytona Snapshot |
| `scripts/generate_profile_matrix.py` | TOML-derived provider/profile matrix |
| `scripts/generate_stream_fixture.py` | TUI turn-stream fixture check/generate |
| `scripts/openapi_tools.py` | OpenAPI + generated TUI type check/generate |

## Common diagnostic commands

```bash
# supervised logs
ls .fleet_rlm/logs/ && tail -f .fleet_rlm/logs/latest.log

# opt-in disposable provider/mount probe
uv run fleet doctor daytona

# check the immutable snapshot contract
make daytona-snapshot-check

# regenerate the provider/profile matrix and verify
uv run python scripts/generate_profile_matrix.py generate
make check-docs

# regenerate generated contracts after a drift failure
make api-sync
make stream-sync
```

Tests run with `--timeout=30` (thread-based), so a hanging test fails fast. Live lanes need `FLEET_LIVE=1` and explicit credentials.

## Entry points for modification

- Logging and lifecycle: `src/fleet_rlm/chat/`, `src/fleet_rlm/observability/`
- Provider boundary: `src/fleet_rlm/daytona/`
- Diagnostic scripts: `scripts/`
- Client stream handling: `tools/fleet-tui/src/turn/`, `tools/fleet-tui/src/tui/`

## Key source files

| File | Role |
| --- | --- |
| `.fleet_rlm/logs/latest.log` | supervised backend log |
| `.fleet_rlm/logs/mlflow-latest.log` | MLflow tracing log |
| `config/fleet.toml` | profile selection and policy |
| `scripts/daytona_snapshot.py` | immutable snapshot contract |
| `scripts/generate_profile_matrix.py` | provider/profile matrix |
| `scripts/validate_mlflow_tracing.py` | fail-soft tracing validation |
| `tools/fleet-tui/src/turn/fleet-turn-stream.ts` | strict stream lifecycle |
| `tools/fleet-tui/src/tui/sse.ts` | frame and chunk validation |

See [Testing](how-to-contribute--testing) for the lane that exercises each failure mode and [How to contribute](how-to-contribute) for the definition of done that these checks feed into.
