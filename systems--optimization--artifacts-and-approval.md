# Artifacts and approval

Active contributors: Zachary Bensalem

Two files carry the product of an optimization run: the candidate program JSON and its manifest. A
third file, the Session's active compiled program, is what actually serves. `src/fleet_rlm/optimize/artifacts.py`
owns the wrapper that produces candidates, the gate that judges them, the manifest schema, the
approval check, and the loader that reads the active file. `src/fleet_rlm/optimize/evidence.py` owns
the strict gold schema for artifacts and delegation plus the host-side collection and comparison of
execution evidence.

## Purpose

Compilation is expensive and wrong candidates are plausible. The artifact design makes three things
hard:

- **Installing something that was not evaluated.** Approval compares the bytes on disk with the
  digest in the manifest.
- **Installing something evaluated on a different runtime.** Approval compares recorded dependency,
  configuration, code, and incumbent identities with freshly computed ones.
- **Rolling back through an old manifest.** There is no rollback command. An old manifest fails the
  identity comparison. Recovery is to reevaluate against the current incumbent.

Gold expectations are also deliberately outside the program. A rollout receives the task and
workspace, not the answer, expected values, route label, or structured artifact requirements.

## Directory layout

```text
.fleet/compiled/
├── <session>.json                     active program, written only by approval
├── candidates/
│   ├── <session>-<uuid>.json          evaluated candidate program
│   └── <session>-<uuid>.manifest.json manifest for that candidate
└── runs/<session>-<uuid>/             GEPA search logs
```

`compiled_program_dir` defaults to `.fleet/compiled` and is configurable through
`FLEET_COMPILED_PROGRAM_DIR`. The active path is always `<dir>/<session>.json`.

## Key abstractions

| Abstraction | Code | Role |
| --- | --- | --- |
| `IsolatedFleetProgram` | `src/fleet_rlm/optimize/artifacts.py` | Wraps a program so each forward builds a private engine and always tears it down |
| `promotion_gate` | `src/fleet_rlm/optimize/artifacts.py` | Pure recomputation of the promotion policy over stored passes |
| `EvaluationGate` | `src/fleet_rlm/optimize/artifacts.py` | `passed` plus immutable reason tuple |
| `ArtifactManifest` | `src/fleet_rlm/optimize/artifacts.py` | Version, digest, lineage, evaluation, gate, dependencies |
| `approve_candidate` | `src/fleet_rlm/optimize/artifacts.py` | Rechecks everything, then writes atomically |
| `atomic_write` | `src/fleet_rlm/optimize/artifacts.py` | `mkstemp`, `fsync`, `os.replace`, cleanup |
| `CompiledProgramFile` | `src/fleet_rlm/optimize/artifacts.py` | Reads, validates, and applies the active program |
| `StructuredExpectations` | `src/fleet_rlm/optimize/evidence.py` | Versioned, strict gold for artifacts and children |
| `ArtifactExpectation` | `src/fleet_rlm/optimize/evidence.py` | One artifact path, kind, expected content, tolerance, execution rules |
| `ChildExpectation` | `src/fleet_rlm/optimize/evidence.py` | Required child inputs and promoted artifacts |
| `collect_artifacts` | `src/fleet_rlm/optimize/evidence.py` | Bounded host collection of `artifacts/` bytes and digests |
| `verification_entries` | `src/fleet_rlm/optimize/evidence.py` | Execution configuration only, never expected results |

## Candidate lifecycle

```mermaid
stateDiagram-v2
    [*] --> Evaluated: GEPA selected a candidate, three paired passes recorded
    Evaluated --> GateFailed: promotion_gate reports reasons
    Evaluated --> GatePassed: all conditions satisfied
    GateFailed --> [*]: manifest saved, no approval offered
    GatePassed --> AwaitingApproval: candidate and manifest on disk
    AwaitingApproval --> Stale: incumbent, config, code, or dependency changed
    Stale --> [*]: reevaluate against the current incumbent
    AwaitingApproval --> Active: approve_candidate rechecks and writes atomically
    Active --> Superseded: a later approval replaces the file
    Superseded --> [*]
```

A candidate is identified by `version` (`<session>-<uuid>`) and a SHA-256 digest of its program
bytes. The manifest is written next to it with the same stem and a `.manifest.json` suffix. Nothing
outside `approve_candidate` writes the active path.

## Manifest and identity

`ArtifactManifest` is a frozen dataclass with these fields:

| Field | Content |
| --- | --- |
| `version` | `<session>-<uuid>` |
| `digest` | SHA-256 of the candidate program file |
| `created_at` | ISO 8601 UTC timestamp with seconds precision |
| `dataset_lineage` | Split digest, split policy, seed, and train/dev/holdout counts |
| `evaluation` | Policy version, summarized passes per stage, changed components, cache marker |
| `gate` | `passed` and `reasons` |
| `dependencies` | Version and digest identities used at evaluation time |

The dependency map is produced by `approval_evidence` and contains `dspy`, `gepa`, `mlflow`,
`fleet_rlm`, `python`, `scorer` (`fleet-metric-v6`), `configuration_digest`, `code_digest`, and
`incumbent_digest`. `code_digest` hashes every `*.py` file under the installed package, so any source
change invalidates prior evidence. `configuration_digest` comes from the effective settings for the
Session, including persisted overrides.

`approve_candidate` performs these checks in order:

1. Recompute `promotion_gate` from `manifest.evaluation`. A failure raises with the stored reasons.
2. Require `dict(manifest.dependencies) == dict(evidence)` exactly. A difference raises
   `candidate evidence is stale; reevaluate against the current incumbent and configuration`.
3. Require `evidence["incumbent_digest"]` to equal the SHA-256 of the current active file, or the
   empty string when no file exists.
4. Require the candidate bytes to hash to `manifest.digest`.
5. Reject a symlinked destination.
6. Write with `atomic_write`.

The gate itself is recomputed, not read. `promotion_gate` refuses an obsolete `policy_version`, needs
exactly three passes per stage, rejects non-finite or out-of-range scores and quality, requires
`usage_available == 1.0`, requires zero candidate holdout errors, requires a nonempty all-1.0 critical
holdout list, requires strictly improved dev mean and non-worse holdout mean, requires non-regressed
aggregate quality on both splits, and requires a changed instruction or Flex component.

Because the third pass and the digest checks use the same functions at approval time, a saved verdict
cannot authorize a different program.

## Loading the active program

`CompiledProgramFile` is a small state machine around one path:

- `load_initial(program)` applies the file when it exists at engine construction.
- `reload_if_changed(program)` compares `(st_mtime_ns, st_size)` with the values recorded at the last
  load and reapplies only when they differ. The engine calls it at the start of every Turn.
- Reads reject a symlink or non-regular file and cap the artifact at 10 MB.
- The JSON must be an object. If every key starts with `program.` or equals `metadata`, the prefix is
  stripped, which accepts saves from `IsolatedFleetProgram`.
- The loaded state is merged over `program.dump_state()`, so a predictor added after the artifact was
  written keeps its current state instead of disappearing.
- `program.load_state` is called only after DSPy has trial-loaded a copy, so a malformed artifact
  leaves the live program unchanged.
- On success the loader records the new stat and the content digest. The digest is what GEPA records
  as `incumbent_digest` on the next run.

The practical result is that an approved candidate begins serving at the next Turn without a restart,
and a failed load is visible as an unchanged program rather than a broken engine.

## Execution evidence

Evidence is collected by the host, from the sandbox, before the sandbox is disposed. The engine's
`_execution_evidence` builds it after the program returns and replaces anything the candidate put in
`prediction["execution_evidence"]`.

`collect_artifacts` reads only paths under `artifacts/`, caps each file at 64,000 bytes, caps the
collection at 32 files and 256,000 total bytes, and records a SHA-256 plus base64 bytes per file. If
any file is unreadable or a limit is hit, the result is `complete: false` rather than an exception.
`artifact_correctness` treats incomplete evidence as zero, because a missing required artifact is a
failure, not an inapplicable check.

Python artifacts are the one case where content alone is insufficient. `verification_entries` extracts
only the path and timeout from the gold, and the engine calls
`sandbox_mgr.verify_python_artifact(path, timeout_seconds)` inside Daytona. The resulting receipt must
be complete, match the artifact digest, and match the declared exit code and optional stdout. The
expected content and expected output never enter the sandbox as gold.

Delegation evidence is the child lifecycle record: status, input path set, and promoted artifact
receipts with digests. `delegation_correctness` matches each required child to one unused successful
child with the same input set, the required artifact suffixes, and matching promoted digests. It also
requires `children_complete`.

### Gold schema

`StructuredExpectations` is a strict Pydantic model: unknown fields and type coercion are rejected,
`schema_version` is the literal `1`, artifacts are capped at 32, and children at 32. An artifact
declares `path` under `artifacts/`, one of `text`, `json`, `csv`, or `python`, an expected value, an
optional numeric tolerance, and for CSV a nonempty unique `key_columns` list. A `python` artifact
must end in `.py` and set `execute: true`; non-Python artifacts must not execute. Timeouts are 1 to 60
seconds. A child declares normalized workspace `input_paths` (at most 100, no duplicates) and
promoted artifact suffixes.

The whole payload is capped at 256,000 bytes. `parse_expectations_file` reads and validates an
expectations JSON file under the same limit.

## Exclusion rules

Three exclusions protect the meaning of the evidence:

1. **Gold is not an input.** `IsolatedFleetProgram.forward` forwards only workspace manifest, Skills
   catalog, memory summary, task, Session history, and the replay context. Structured expectations
   are attached to the engine as verification configuration, not as prompt text.
2. **Benchmark traces are not training data.** Cases labeled `review_status=benchmark` are excluded by
   `curate_dataset`. They may be run and scored, but GEPA must not train or validate on them.
3. **Unselected or changed replays are not eligible.** Only approved, gold-labeled Turns with an
   intact selected snapshot that matches the trace task, manifest, and file digests enter curation.

## Integration points

- Candidate production and validation passes: [GEPA runner](systems--optimization--gepa-runner).
- Metric and objective semantics: [Evaluation and metrics](systems--optimization--evaluation-and-metrics).
- Loader call sites: `src/fleet_rlm/engine/programs.py` and `src/fleet_rlm/session.py`.
- Host evidence collectors: `src/fleet_rlm/sandbox/manager.py`.
- Conceptual overview: [Artifacts and evidence](primitives--artifacts-and-evidence).

## Entry points for modification

- Change the gate in `promotion_gate`. Bump `APPROVAL_POLICY_VERSION`; older manifests then fail with
  `obsolete approval policy`.
- Change the dependency set in `approval_evidence`. Every key is compared exactly, so adding a key is
  a breaking change for existing manifests.
- Change loader behavior in `CompiledProgramFile`. Keep the size cap, symlink rejection, merge with
  current state, and trial-load.
- Change gold schema in `src/fleet_rlm/optimize/evidence.py`. Keep strictness and keep expected values
  out of `verification_entries`.
- Do not add a command that writes the active path without `approve_candidate`.

## Key source files

| File | Lines | Contents |
| --- | --- | --- |
| `src/fleet_rlm/optimize/artifacts.py` | 232 | Wrapper, gate, manifest, approval, atomic write, loader |
| `src/fleet_rlm/optimize/evidence.py` | 283 | Gold schema, artifact and delegation checks, evidence collection |
| `src/fleet_rlm/optimize/gepa.py` | 511 | Produces candidates and manifests, invokes the gate |
| `src/fleet_rlm/engine/programs.py` | - | Attaches host evidence and drives the compiled loader |
| `src/fleet_rlm/sandbox/manager.py` | - | Workspace reads, Python artifact verification, evidence collection |
| `src/fleet_rlm/store/db.py` | - | Review-label curation rows that tie labels to replays |
| `docs/reference/evaluation.md` | - | Approval and evidence policy text |

## Related

- [Optimization](systems--optimization)
- [GEPA runner](systems--optimization--gepa-runner)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Artifacts and evidence](primitives--artifacts-and-evidence)
- [Session and workspace](systems--session-and-workspace)
- [Design decisions](background--design-decisions)
