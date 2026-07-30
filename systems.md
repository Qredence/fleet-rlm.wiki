# Systems

The backend is organized into subsystems that are composed once at lifespan and retrieved by routes through dependency aliases. This index lists each subsystem with its page.

## Subsystems

| Subsystem | Page | What it does |
| --- | --- | --- |
| Turn pipeline | [turn-pipeline/](turn-pipeline/index.md) | Turn preparation, coordination, lifecycle, streaming, and settlement for each RLM Turn |
| RLM runtime | [rlm-runtime/](rlm-runtime/index.md) | DSPy contract, model bundles, signatures, and recursive call budgets built on `dspy==3.3.0b1` |
| Daytona runtime | [daytona-runtime/](daytona-runtime/index.md) | Sandbox provisioning, interpreter leases, workspace Volume gateway, and provider diagnostics |
| Sessions and history | [sessions-history.md](systems--sessions-history) | Session catalog and byte-budgeted `read_session_history` replay |
| Artifacts | [artifacts.md](systems--artifacts) | Artifact Candidate capture, promotion on Turn Commit, and the artifact reader |
| Files and workspace | [files-workspace.md](systems--files-workspace) | Attachment lifecycle and the append/update-only Session Workspace |
| Skills | [skills.md](systems--skills) | Static bundled Skill catalog and progressive instruction loading |
| Persistence | [persistence.md](systems--persistence) | SQLAlchemy engine, repositories, turn state store, and Alembic schema ownership |
| Composition | [composition.md](systems--composition) | Lifespan runtime inventory installers and disposal |
| Configuration | [configuration.md](systems--configuration) | Committed TOML policy, profiles, and the loopback settings editor |
| Observability | [observability.md](systems--observability) | Fail-soft MLflow tracing and RuntimeEvents projection over SSE |

## Related pages

- [Architecture](overview--architecture)
- [Backend service](applications--backend-service)
