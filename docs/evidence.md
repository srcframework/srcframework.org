# The Evidence Model

SRCF's central mechanism is a required closing status block, attached to
every finding, gate, and certification. It exists to stop confidence
from being implied instead of stated.

## The four categories

```
Proven
  What was directly verified with evidence.

Unverified
  What was not proven, even if believed likely.

Assumptions
  Any assumptions being relied on.

Next Validation
  The event, test, or evidence that would close remaining uncertainty.
```

Every SRCF finding, gate, or certification report ends with this block,
filled in honestly — including when the honest answer for "Proven" is
short, and "Unverified" is long. A report where everything is neatly
"Proven" is more likely to be underreporting uncertainty than to be a
genuinely complete release.

## What counts as evidence

Evidence is something a third party could independently check and reach
the same conclusion from. Concretely:

- A test result, with the test itself available to re-run.
- A hash, checked against a specific artifact.
- A log entry, a query result, a real request/response.
- A direct read of the actual source code or configuration, not a
  recollection of what it's believed to do.

What is *not* evidence, on its own:

- "It should work" — an inference, not a verification.
- "We tested this before" — evidence about a *different* artifact,
  unless the artifact is provably unchanged (see Release Certification
  in [`lifecycle.md`](lifecycle.md) — this is exactly why RC Code Freeze
  exists).
- A confident assertion with no reproducible check behind it.

## Terminology

- **Finding** — a specific defect, risk, or discrepancy, scoped and
  described precisely enough that someone else could reproduce it.
- **Invariant** — a behavior that must always hold (e.g., "PHI never
  appears in redacted output").
- **Gate** — a release checkpoint containing one or more
  findings/invariants, resolved to one of: Certified, Certified after
  fixes, Certified with known limitations, or Deferred.
- **Certification** — an evidence-based statement that a defined scope
  meets its requirements.
- **Release Decision** — a separate Go/No-Go judgment made after
  certification evidence is reviewed. See
  [`certification.md`](certification.md) for why these stay separate.

## Wording discipline

Prefer plain, calibrated language: "verified," "observed," "evidence
supports." Avoid stronger claims than the evidence supports — "the API
returned inconsistent results" is provable directly; "the API has a
caching bug" is a root-cause claim that needs its own isolated
reproduction before it can be stated as fact. Avoid unnecessarily stiff
or formal phrasing for its own sake — clarity beats cleverness in these
documents.
