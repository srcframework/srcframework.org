# Governance

## Editorial Rule ER-001 — The standard describes patterns, not product history

The SRCF specification, principles, and documentation shall not depend
on or identify specific products, unless the document is explicitly
designated as an example or case study (i.e., lives under
[`examples/`](../examples/)).

**Reason:** the framework must remain implementation-independent.
Products validate the framework; they do not define it. If a statement
in the standard is only true for one specific product, that's a sign it
belongs in an example, not in the framework itself.

**Directory boundary this implies:**

```
docs/           <- framework (no product names)
specification/  <- standard (no product names)
templates/      <- generic (no product names)
examples/       <- product-specific (product names allowed)
```

Only `examples/` may name specific products.

**Discovered, not designed in advance:** this rule was written after
being violated three separate times in the first night of drafting —
a product name kept surfacing in `introduction.md`, `domains.md`, and
`roadmap.md` despite an explicit, standing instruction to keep it out.
Each time, the fix was the same: replace the specific product reference
with a description of the release *type* (a signed desktop application,
a production website), and point to `examples/` for anything that
needed to stay concrete. That repeated pattern is why this is written
down as a rule rather than left as something to remember each time.

## Editorial Rule ER-002 — Clarifying examples amend a record; changing its substance requires a new one

A decision record may be edited after it's written to add clarifying
examples that illustrate an already-correct decision — this does not
change what was decided, only how clearly it's explained (see DR-015 and
DR-016 in [`decision-records.md`](decision-records.md) for worked
examples). What's not permitted is changing the substance of a decision
after the fact. If a decision turns out to be wrong or incomplete in
substance, a new record supersedes it (see DR-011), and the original
stays exactly as first written, for history.

**Reason:** the "not rewritten retroactively" rule below exists to
preserve provenance — so a future reader can trust that what a record
says is what was actually decided at the time. Examples that clarify
without changing substance don't threaten that; silently changing the
substance would.

## Three clocks, three layers

This repository separates three kinds of change, each moving at its own
pace:

- **Engineering Records (ER)** — govern the governance itself: the rules
  for how decisions get recorded, amended, and superseded. Change rarely,
  because governance should be stable.
- **Design Rationale (DR)** — explain why a specific design decision
  exists. Evolve as design understanding improves: amended in place under
  ER-002 when a refinement doesn't change the underlying decision,
  superseded by a new record when it does.
- **Normative documents** (`docs/`, eventually `specification/`) —
  contain what implementers actually follow. Change only through
  deliberate adoption, intentionally lagging behind DRs until a recorded
  decision is consciously incorporated, not automatically the moment it's
  written down.

A reviewer can see why a rule exists before it becomes normative;
proposed improvements accumulate without silently changing the
specification; the specification stays stable while the reasoning behind
it keeps maturing. Named explicitly here so a future editor doesn't have
to reconstruct it from behavior — it's been the operating model since
early in this repository's history, not a new decision as of this
writing.

## How this repository is governed, for now

Single-maintainer project as of this writing. Decisions are recorded in
[`decision-records.md`](decision-records.md) when made, not rewritten
retroactively (see Editorial Rule ER-002 above for what counts as a
permitted clarification versus a change requiring a new record). A
contribution model, and any process for accepting outside changes, is
future work — not yet defined, because there isn't yet a track record of
outside contributions to govern.
