# TODOs and FIXMEs

The 2026-08-11 scan found no TODO, FIXME, HACK, or XXX markers in
`src/`, `tests/`, `scripts/`, or `tools/fleet-tui/`. The only tracked TODOs
are three adjacent reminders in `Makefile`:

1. Remove the Pygments ignore after Pygments ships a patched release.
2. Remove the pip-audit ignore after the `uvx pip-audit` runtime no longer
   requires it.
3. Remove the DiskCache ignore after upstream ships its patched release.

These are security-maintenance TODOs, not product backlog items. The current
Makefile keeps the suppressions narrow and documents them beside the security
check. When an upstream release resolves one, update the dependency policy,
run the security lane, remove only that suppression, and verify the diff.

Searches also found legitimate historical words such as “deprecated” in test
fixtures, error messages, migration documentation, and removed-surface checks.
Those matches are not open TODOs. In particular, do not treat
`scripts/check_harness_engineering.py`'s removed-path assertions as stale code:
they are regression guards against reintroducing retired surfaces.
