# Configuration

All environment configuration flows through the pydantic `Settings` class in `backend/src/fleet_rlm/config.py`, with prefix `FLEET_`, `env_file=".env"`, `extra="ignore"`, and `hide_input_in_errors=True`. `backend/.env.example` documents the common variables. Mutable limits and model defaults can also be overridden in the workspace settings table through `GET`/`PATCH`/`DELETE /api/settings` (see [Deployment settings](features--deployment-settings)).

## Database and storage

| Variable | Default | Notes |
| --- | --- | --- |
| `FLEET_DATABASE_URL` | required | Pooled runtime URL; psycopg dialect (`postgresql://` is rewritten to `postgresql+psycopg://`) |
| `FLEET_DATABASE_DIRECT_URL` | required | Direct URL for migrations and Alembic |
| `FLEET_DB_POOL_SIZE` | 2 | SQLAlchemy pool size (`prepare_threshold=None` for PgBouncer) |
| `FLEET_DB_MAX_OVERFLOW` | 5 | |
| `FLEET_DB_POOL_RECYCLE_SECONDS` | 300 | |
| `FLEET_S3_BUCKET` | `fleet-workspaces` | Private object storage bucket |
| `FLEET_S3_ENDPOINT_URL` | none | Required for object storage; `ObjectStorage` raises without endpoint and credentials |
| `FLEET_S3_REGION` | `eu-central-1` | |
| `FLEET_S3_ACCESS_KEY_ID`, `FLEET_S3_SECRET_ACCESS_KEY` | none | Secrets |

## Daytona sandboxes

| Variable | Default | Notes |
| --- | --- | --- |
| `FLEET_DAYTONA_API_KEY` | required | Secret |
| `DAYTONA_API_SERVICE_KEY` | none | Optional separate host credential for dataset volumes and helper sandboxes (no `FLEET_` prefix) |
| `FLEET_DAYTONA_IMAGE` | `fleet-rlm-py313-dspy35-v2` | Registered image ID or name; `fleet-rlm sandbox` writes `fleet-rlm-<version>` |
| `FLEET_DAYTONA_REGION` | none | Filters pending workspace searches; keep consistent across workers |
| `FLEET_DAYTONA_IDLE_TIMEOUT_MINUTES` | 15 | 1–1440 |
| `FLEET_DAYTONA_MAX_LIFETIME_MINUTES` | 480 | 1–1440 |
| `FLEET_DAYTONA_NETWORK_ALLOW_DOMAINS` | `[]` | |
| `FLEET_DAYTONA_OPTIMIZE_SPOT` | `false` | Offline optimization sandbox pool |
| `FLEET_DAYTONA_OTEL_ENABLED` | `false` | SDK transport spans; enabled only in explicit fixture experiments unless interactive |
| `FLEET_DAYTONA_EXEC_TIMEOUT_SECONDS` | 120 | 5–600; Python cell timeout |
| `FLEET_DAYTONA_DATASET_VOLUME` | `fleet-eval-datasets` | Non-empty legacy dataset volume name |

`DAYTONA_V2_API_URL` must be unset; `make dev-backend` and `fleet-rlm serve` remove it.

## Models and decisions

| Variable | Default | Notes |
| --- | --- | --- |
| `FLEET_LLM_MODEL` | required | Primary chat model |
| `FLEET_SUB_LLM_MODEL` | required | Sub-LM for batched queries and delegation |
| `FLEET_LLM_API_KEY` | required | Secret |
| `FLEET_LLM_BASE_URL` | none | |
| `FLEET_DECISION_MODEL` | `typesafe:jev-latest` | Decision gate model (Noul/Choice/Score); pin exact TypeSafe Jev snapshot for calibrated gates |
| `TYPESAFE_API_KEY` | none | No `FLEET_` prefix, needed for TypeSafe decision model |
| `FLEET_CREDENTIALS_ENCRYPTION_KEY` | none | Fernet key or passphrase ≥16 chars for provider registry encryption |
| `FLEET_ALLOW_PRIVATE_LLM_ENDPOINTS` | `false` | SSRF guard bypass for private endpoints |
| `FLEET_ALLOW_LOCAL_INTERPRETER` | `false` | |

## RLM limits and history

| Variable | Default | Range |
| --- | ---: | --- |
| `FLEET_RLM_MAX_ITERS` | 20 | 1–100 |
| `FLEET_RLM_MAX_LLM_CALLS` | 50 | 1–500 (shared call budget, also delegation cap) |
| `FLEET_RLM_MAX_OUTPUT_CHARS` | 10,000 | 500–200,000 |
| `FLEET_RLM_MAX_DEPTH` | 4 | 1–7 |
| `FLEET_HISTORY_MAX_TURNS` | 8 | 0–100 |
| `FLEET_HISTORY_MAX_CHARS` | 16,000 | 1,000–200,000 |

`RLM_LIMITS` in `backend/src/fleet_rlm/config.py` lists the non-secret fields included in evaluation fingerprints.

## Artifact publication and scanning

| Variable | Default | Notes |
| --- | ---: | --- |
| `FLEET_ARTIFACT_SCAN_MAX_ENTRIES` | 10,000 | Positive integer; directories, skipped entries, unchanged files count |
| `FLEET_ARTIFACT_SCAN_MAX_BYTES` | 2 GiB | Max hashed bytes before transfer; scans also stop at 64 nested directories |
| `FLEET_ARTIFACT_MAX_FILES` | 32 | New/changed artifacts per turn; 0 disables one limit |
| `FLEET_ARTIFACT_MAX_FILE_BYTES` | 64 MiB | |
| `FLEET_ARTIFACT_MAX_TOTAL_BYTES` | 128 MiB | |

`ARTIFACT_LIMITS` lists these fields. An explicit zero disables that limit.

## Access, deployment, and concurrency

| Variable | Default | Notes |
| --- | --- | --- |
| `FLEET_SHARED_DEPLOYMENT` | `false` | Requires distinct non-empty workspace and admin tokens; rejects ChatGPT plan mode |
| `FLEET_API_BEARER_TOKEN` | none | Workspace bearer token (secret) |
| `FLEET_PROVIDER_ADMIN_TOKEN` | none | Provider admin bearer token (secret) |
| `FLEET_CHATGPT_PLAN_ENABLED` | `false` | Local installs only |
| `FLEET_CORS_ORIGINS` | `["http://localhost:5173"]` | JSON list |
| `FLEET_MAX_CONCURRENT_TURNS_PER_WORKER` | 16 | 1–256 |
| `FLEET_STALE_RUN_TIMEOUT_SECONDS` | 900 | 30–86,400; reaping stale roots and turn admission deadline base |
| `FLEET_CHAT_MAX_BODY_BYTES` | inherits app 1 MiB | Optional positive integer; chat route limit |

## Skills, evaluation, and optimization

| Variable | Default | Notes |
| --- | --- | --- |
| `FLEET_SKILLS_DIR` | `skills` | Bundled/installed Skill directory; legacy `.installed` files are no longer read after migration 0015 |
| `FLEET_INSTALLED_SKILLS_FILE` | none | Snapshot of installed Skills for offline optimizer workers |
| `FLEET_OPTIMIZED_PROGRAM_PATH` | none | Local optimized RLM program artifact |
| `FLEET_SKILL_SELECTOR_PATH`, `FLEET_MEMORY_GATE_PATH` | none | Local calibrated decision artifact paths |
| `FLEET_OPTIMIZATION_DATABASE_URL` | none | Isolated branch URL for optimization workers (rewritten to psycopg) |
| `FLEET_NEON_API_KEY`, `FLEET_NEON_PROJECT_ID`, `FLEET_NEON_PARENT_BRANCH_ID` | none | Automatic Neon branch provisioning for evaluation |
| `FLEET_OPTIMIZATION_STALE_TIMEOUT_SECONDS` | 3600 | 60–86,400 |
| `FLEET_OPTIMIZATION_HEARTBEAT_STALE_SECONDS` | 300 | 30–86,400; startup reaping |
| `FLEET_EVAL_DATASETS_DIR` | `eval_datasets` | Bundled datasets |
| `FLEET_ARTIFACT_CACHE_DIR` | temp `fleet-rlm-artifacts` | Private optimizer cache dir (`ensure_private_cache_dir`) |
| `TAVILY_API_KEY` | none | Optional host-only key for web-research Skill (no `FLEET_` prefix) |

## Tracing

| Variable | Default | Notes |
| --- | --- | --- |
| `FLEET_MLFLOW_TRACKING_URI` | none | Empty disables MLflow; async delivery verified at startup |
| `FLEET_MLFLOW_EXPERIMENT` | `fleet-rlm` | Optimization jobs use `<experiment>-optimization` |
| `FLEET_MLFLOW_FULL_TRACE_CAPTURE` | `false` | Retains task/context/outputs for synthetic replay; rejects default/blank/`fleet-rlm` experiment names |

## Related pages

- [Deployment settings](features--deployment-settings)
- [Security](security)
- [Getting started](overview--getting-started)
- [Deployment](deployment)
- [Providers and models](features--providers-and-models)
