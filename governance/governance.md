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

## How this repository is governed, for now

Single-maintainer project as of this writing. Decisions are recorded in
[`decision-records.md`](decision-records.md) when made, not rewritten
retroactively. A contribution model, and any process for accepting
outside changes, is future work — not yet defined, because there isn't
yet a track record of outside contributions to govern.
