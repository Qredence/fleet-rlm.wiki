# Artifact publication
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Artifacts are the durable, addressable outputs of a Run: text, markdown, or
JSON results that survive the sandbox and can be downloaded later by id.
The publication contract is strict about one thing: nothing becomes public
until the Turn commits. Catalog and storage detail lives in
[systems/artifacts](systems--artifacts).

## How it works

### Candidate staging during the Run

While the RLM executes, it can publish Artifact Candidates directly into the
Session Workspace through workspace tools. A candidate
(`ArtifactCandidate` in `src/fleet_rlm/artifacts/models.py`) records
ownership (user, workspace, session, run), kind (`text`, `markdown`,
`json`), size, a SHA-256 checksum, a private staging path, and the durable
path it wants to occupy. Candidates stay private: they are not Artifacts and
are not visible through the API.

### Promotion at Turn Commit only

`RunLifecycle.finish()` is the single owner of promotion. Inside the atomic
commit window it validates the whole candidate batch through
`ArtifactPromotion.validate` (`src/fleet_rlm/artifacts/promotion.py`),
which rejects candidates with wrong ownership, duplicate ids or locations,
identical staging and durable paths, traversal-shaped paths, sizes outside
1 byte to the configured cap (`max_artifact_bytes`, default 10 MiB in
`src/fleet_rlm/config/loader.py`), or malformed checksums. Only after the full
batch validates does the lifecycle:

1. read each staged candidate through a bounded `RunArtifactSink`;
2. re-verify size and SHA-256 against the candidate metadata;
3. write verified bytes to the durable location; and
4. write the catalog rows inside the same commit transaction.

A commit that fails after some durable bytes were written rolls back the
writes in reverse order, so orphan bytes from a failed commit are removed,
not left to be garbage-collected later. Events about promoted artifacts ride
the normal event stream as `artifact` kind; see
[canonical events](features--canonical-events).

### Public read

Committed Artifacts are readable by opaque id only:

- `GET /api/artifacts/{artifact_id}` returns `ArtifactRef` metadata
  (`src/fleet_rlm/api/routes/artifacts.py`).
- `GET /api/artifacts/{artifact_id}/content` streams the bytes with the
  recorded media type, a sanitized download filename derived from kind and
  title, an `ETag` holding the quoted SHA-256, and
  `X-Content-Type-Options: nosniff`.

`ArtifactReader` in `src/fleet_rlm/artifacts/reader.py` scopes every lookup
to the caller's workspace, re-verifies bytes against the stored checksum on
read, and reports integrity failures as 404 rather than serving corrupt
content. Storage references never leave the module.

### Verified CLI download

The terminal client's download lane (`tools/fleet-tui/src/cli-core.ts`,
`fleet artifact <uuid> --output <path>`) downloads the bytes, hashes them
locally with SHA-256, compares against the server-provided checksum, and
only then atomically saves the file, printing
`Saved verified artifact to <path>`. A mismatch fails the command without
writing the target file.

## Integration points

- [Turn execution](features--turn-execution): promotion happens inside the commit
  stage of `RunLifecycle.finish()`.
- [systems/files-workspace](systems--files-workspace):
  candidates stage through Session Workspace publication.
- [Attachments](features--attachments): the input-side counterpart with the same
  volume-plus-catalog split and checksum discipline.
- [primitives/artifacts-and-attachments](primitives--artifacts-and-attachments):
  the shared domain types.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/artifacts/models.py` | `ArtifactCandidate`, `ArtifactRef`, kinds and media types |
| `src/fleet_rlm/artifacts/promotion.py` | Pure batch validation policy before durable writes |
| `src/fleet_rlm/artifacts/reader.py` | Scoped, integrity-checked reads of committed Artifacts |
| `src/fleet_rlm/api/routes/artifacts.py` | Metadata and content routes with integrity headers |
| `tools/fleet-tui/src/cli-core.ts` | Verified, atomic artifact download in the terminal client |
