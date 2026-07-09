# Roadmap

Current status: **v0.1, freshly extracted.** SRCF has been applied in
full to two real releases (a signed desktop application and a
production website), and this repository is the first attempt to
document it as a standalone, reusable framework rather than
process notes embedded in one product's release docs.

## What exists today

- Core principles, evidence model, lifecycle, and domains documented
  (see [`docs/`](.))
- Two real, complete applications of the framework, as evidence (see
  [`examples/`](../examples/))
- Initial directory structure for a formal specification, templates,
  governance, and reference material

## What's genuinely unproven

Per the framework's own evidence-first principle, this section is
deliberately honest about what hasn't been validated yet, rather than
implying broader adoption or maturity than actually exists:

- SRCF has only been applied by its original author, to two releases of
  related products. It has not yet been tried by an independent team,
  on an unrelated codebase.
- The Operations domain (see [`domains.md`](domains.md)) has the
  thinnest evidence of the eight domains — sustained post-release
  monitoring hasn't been exercised long enough to generalize from.
- The formal specification (`specification/srcf-v0.1.md`) does not yet
  exist as a precise, versioned document — today's docs are the
  narrative version, not the specification.
- No conformance process exists yet for a third party to credibly claim
  "this release conforms to SRCF."

## Deferred concepts (proposed, not yet adopted)

Ideas proposed during design work but explicitly not promoted to the
specification, per the framework's own principle: don't generalize before
repeated validation. Tracked here so they aren't lost, and so they aren't
mistaken for adopted requirements. See
[`decision-records.md`](../governance/decision-records.md) for the full
reasoning behind each.

- **Certification Classes (Bronze/Silver/Gold)** — DR-005. Both example
  releases were certified as a single pass/fail-style outcome, not
  against a tiered maturity model; no real release has yet needed a
  tiered distinction.
- **Evidence Governance** (per-gate evidence lifetimes, blast radius,
  evidence reuse across certification cycles) — DR-010. One data point so
  far (a single design session), not yet exercised across repeated
  application.

Promote to the specification only once a real release or certification
cycle actually needs one of these — not because the idea is appealing on
its own.

## Planned next steps

1. Formal specification (`specification/srcf-v0.1.md`), precise enough
   that "does this release conform" has an actual answer.
2. Reusable templates extracted from the real checklists used on the
   two example releases documented in `examples/`.
3. A third, independent application of the framework — ideally to a
   different kind of release (per the framework's own principle: only
   generalize after repeated validation, not after two data points).
4. Public specification review, once there's something concrete enough
   to review.

**Specification Readiness Signal**, rather than a subjective judgment
call or a rigid one-session rule: the initial normative specification
draft is ready to begin when editorial review consistently concludes that
new discussions primarily reaffirm, clarify, or refine existing decisions
rather than introduce new *conceptual* decisions — not simply when a
single session happens to add zero entries to
[`decision-records.md`](../governance/decision-records.md).

Not every new decision record indicates the model is still unstable. An
editorial/process record (an ER-series rule — see DR-008, DR-017) is a
different kind of growth than a conceptual one (DR-009, DR-014): the
first is the governance process maturing, the second is the model still
moving. Watch the conceptual ones. When those stop appearing and new
architectural questions consistently resolve to "that's already covered"
instead, the conceptual model has stabilized enough for normative
drafting.

## Explicitly not planned yet

Launch/adoption strategy, external contribution process, and any claim
of "standard" status are all deliberately out of scope until there's
more than two examples and one author behind this. See
[`governance.md`](../governance/governance.md) for how that will be
revisited as evidence accumulates.
