# Design decisions

Each decision below lists what was chosen, why, the consequence, and where it lives in code. The
"why" is drawn from comments, `ARCHITECTURE.md`, and commit messages; where intent is not recorded,
the inference is marked as such.

Active contributors: Zachary Bensalem

## One Store, one SQL file

**Decision:** every SQL statement lives in `src/fleet_rlm/store/db.py`, over one psycopg pool.

**Why:** a single place to audit queries, migrations, and Turn commits.

**Consequence:** the file is 876 lines and any persisted behavior change touches it. Schema changes
must use numbered additive migrations recorded in a ledger.

## Workspace bytes on the Daytona Volume

**Decision:** `refactor(store)!: use the Daytona Volume as the only workspace file store` (956877e7c,
2026-10-17). Postgres holds Sessions, Turns, memories, and replay snapshots; files live on the
Session Volume.

**Why:** the sandbox already needs the files; duplicating them in Postgres created two sources of
truth.

**Consequence:** file access is remote and bounded by transfer limits. Metadata checks use remote
size and SHA-256 rather than downloading content.

## Marker-line transport instead of an in-sandbox server

**Decision:** each execution is one `run_code` call; the sandbox reports results and host calls as
marker lines (`FLEET_RESULT`, `FLEET_CALL`), and the host replies by uploading a file the sandbox
polls.

**Why:** avoids running a server, token authority, or execution registry inside the sandbox.

**Consequence:** output must be batched, because Daytona sends each stdout write as its own websocket
message and drops the connection on bursts around 2,000 writes per second. The sandbox captures user
output into a bounded buffer and emits one result line.

## Unknown outcomes are explicit

**Decision:** a failed transport aborts the Turn, the root sandbox is stopped, and code is never
replayed. Incomplete streams are labeled unknown, not persisted.

**Why:** after a transport failure, whether code ran is unknowable. Replaying side effects could
duplicate writes.

**Consequence:** recovery means re-asking the user or checking history, not automatic retry.

## Advisory leases for Session ownership

**Decision:** a PostgreSQL advisory lock gives one worker ownership of a Session runtime. Eviction
fences the runtime before releasing the Turn lock; renewal cannot publish a connection after closure
begins.

**Why:** multiple workers can serve the same API, but a Session's in-memory runtime and sandbox must
have one owner.

**Consequence:** durable reads (history, turn status) deliberately skip the lease and use the shared
pool so they work from any worker.

## Host-collected evidence for scoring

**Decision:** score artifacts and delegation from host-collected receipts, not candidate claims.
Structured artifact/delegation gold stays outside model inputs.

**Why:** a model can assert success without evidence.

**Consequence:** scorers need trace evidence and fail closed (`ScorerEvidenceError`) when it is
missing. Missing usage remains unknown rather than estimated.

## One `fleet_metric` for GEPA and evaluation

**Decision:** a single metric with five positional arguments returning
`dspy.Prediction(score, feedback, objective_scores)`.

**Why:** GEPA and evaluation should not drift into different definitions of success.

**Consequence:** other MLflow scorers (relevance, retrieval groundedness, Skill-use discipline) do
not automatically influence search. Changing scoring semantics requires bumping the scorer version.

## Candidate creation is separate from installation

**Decision:** GEPA saves candidates and manifests; nothing installs automatically. Approval rechecks
the incumbent, configuration, code, and dependency identities.

**Why:** stale evidence should not promote a candidate.

**Consequence:** there is no unchecked rollback path. Older manifests require reevaluation.

## Loopback-only HTTP without authentication

**Decision:** the API has no caller authentication and binds `127.0.0.1` by default.
`FLEET_ALLOW_NON_LOOPBACK_BIND=true` permits another address but adds no auth.

**Why:** the runtime is a single-operator tool; building auth would imply a security boundary the
project does not claim.

**Consequence:** non-loopback exposure must sit behind a separately secured boundary. Docs repeat
this rather than implying safety.

## DSPy internals pinned with contract tests

**Decision:** version-sensitive internals (`SandboxLM`, `SHIM_SETUP`, callback identity, usage
tracker, GEPA proposer enumeration) are isolated in `src/fleet_rlm/dspy_support.py` and covered by
native contract tests. DSPy is pinned `>=3.4.1,<3.5`.

**Why:** Fleet depends on behavior DSPy does not export at top level.

**Consequence:** upgrades require revalidating those contracts; the pin is deliberate, not stale.

## Scoped model configuration

**Decision:** model and adapter settings use scoped `dspy.context` overrides; process config is frozen
at startup.

**Why:** global mutation leaks across concurrent Sessions.

**Consequence:** persisted Session mode/model selections override process settings for that Session
only, and `/config` reports effective values and their sources.

## Redaction is best-effort

**Decision:** `activity_preview` and `activity_text` redact labeled secrets and bound size, but no
mechanism claims to detect arbitrary secrets in free text.

**Why:** overclaiming redaction would encourage unsafe sharing.

**Consequence:** only stream trusted workspace content to authorized operators; traces and artifacts
may contain sensitive data.

## Related

- [Refactor to Lite](background--refactor-to-lite)
- [Security](security)
- [Store schema](systems--store--schema-and-migrations)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
