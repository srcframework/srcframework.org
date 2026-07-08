# Evidence Index Template

A single-page index into a release's evidence, so a reader doesn't have
to hunt through an evidence package to find what supports a given
claim. Fill this in as evidence accumulates during certification, not
after the fact from memory.

```markdown
# [Release Name] — Evidence Index

| Claim / Gate | Evidence Level | Location | Verified By | Date |
|---|---|---|---|---|
| [what's being claimed] | A / B / C | [file, path, or query] | [person/tool] | [date] |
```

**Evidence Levels** (see [`../docs/evidence.md`](../docs/evidence.md)):
- **A — Automatically generated:** test/CI output, checksums, signing,
  linter results
- **B — Human-verified:** manual review or testing performed and
  recorded by a person
- **C — Supporting:** screenshots, notes, context that supports but
  doesn't independently prove a finding

## Notes on using this template

- One row per distinct claim, not one row per document — a single
  document (like a smoke-test log) can support several separate claims,
  and each should be traceable individually.
- "Location" should be specific enough that someone else could actually
  go look — a file path and line number, a query that was run, not "in
  the logs somewhere."
- If a claim only has Level C evidence and nothing stronger, that's not
  automatically disqualifying, but it should be visible at a glance
  that it's the weakest evidence tier, not obscured by an index that
  treats all rows as equal.
