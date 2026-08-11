# Reference map

Active contributors: Zachary BENSALEM

Use this section for stable names, paths, configuration keys, data contracts,
and dependency ownership. Product behavior is described in
[features](features); system ownership is described in
[systems](systems).

## Reference pages

| Page | Use it for |
| --- | --- |
| [Configuration](reference--configuration) | TOML schema, profile selection, named environment references, limits, and MLflow policy |
| [Data models](reference--data-models) | SQL tables, domain records, JSON codecs, claims, and durable payload boundaries |
| [Dependencies](reference--dependencies) | Runtime, development, optional, and deliberately isolated dependencies |

## Related maps

| Topic | Page |
| --- | --- |
| API routes and SSE | [API index](api) and [SSE stream](api--sse-stream) |
| Backend source ownership | [Backend service](applications--backend-service) |
| Profiles and non-secret editing | [Profiles and policy](features--profiles-and-policy) |
| Runtime composition | [Composition](systems--composition) |
| Persistence and migrations | [Persistence](systems--persistence) |
| MLflow and failure categories | [Observability](systems--observability) |
| Tests and validation lanes | [Testing strategy](how-to-contribute--testing) |

## Canonical source roots

| Root | Responsibility |
| --- | --- |
| `src/fleet_rlm/api/` | HTTP translation, OpenAPI, SSE |
| `src/fleet_rlm/chat/` | Turn coordination, preparation, lifecycle, commit |
| `src/fleet_rlm/rlm/` | DSPy contract, native RLM, events, routing |
| `src/fleet_rlm/daytona/` | Daytona SDK boundary and runtime resources |
| `src/fleet_rlm/persistence/` | SQLAlchemy models, repositories, claim/recovery helpers |
| `src/fleet_rlm/observability/` | MLflow lifecycle and safe diagnostics |
| `src/fleet_rlm/optimization/` | Evaluator contracts and write-once evidence |
| `migrations/` | Live schema evolution |
| `tools/fleet-tui/` | Maintained terminal client |

Generated OpenAPI and TUI HTTP types are owned by `make api-sync`; do not edit
those generated files by hand.
