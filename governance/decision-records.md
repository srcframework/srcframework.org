# Decision Records

Architectural decisions for SRCF, recorded when made — not rewritten
retroactively as understanding improves. If a decision is later
reversed, a new record is added noting the reversal and why; the
original stays for history.

## DR-001 — Five-layer architecture (2026-07-07)

SRCF is organized as five layers, each depending on the one before it:

```
Vision -> Principles -> Specification -> Reference Implementation -> Certification
```

Tonight's work completed Vision and Principles. Specification, a real
Reference Implementation writeup, and a general (non-product-specific)
Certification process are not yet built.

## DR-002 — Modular specification structure (2026-07-07, not yet written)

The formal specification will be split into 8 parts rather than one
document: Foundation, Terminology, Domains, Evidence Model, Release
Lifecycle, Certification Rules, Conformance, Governance. Not yet
written — this decision only fixes the *shape* the specification will
take.

## DR-003 — Numbered, referenceable requirements (2026-07-07, not yet written)

Specification requirements will use stable identifiers in the form
`SRCF-<AREA>-<NUMBER>` (e.g., `SRCF-REQ-001`, `SRCF-EVD-004`,
`SRCF-CERT-003`), so a requirement can be cited precisely ("complies
with SRCF-EVD-004") rather than referenced by paragraph. **Not yet
written.** Writing numbered requirements carelessly is worse than not
having them yet — each one needs to be precise enough to mean the same
thing every time it's cited, which is real, unhurried work, not
something to produce at the end of an already long session. This
decision fixes the identifier scheme; the requirements themselves are
future work.

## DR-004 — Evidence levels (2026-07-07, proposed, grounded in real practice)

Not all evidence is equal, and the specification should say so
explicitly rather than treating a checksum and a screenshot as
interchangeable. Proposed three levels, which map onto what actually
happened across the two example releases in `examples/`:

- **Level A — Automatically generated.** CI/test output, code signing,
  checksums, automated content-linter results.
- **Level B — Human-verified.** Architecture review, security review,
  manual validation performed by a person and recorded, including a
  human's direct confirmation that a live workflow actually worked.
- **Level C — Supporting evidence.** Screenshots, notes, approvals —
  context that supports a finding without independently proving it.

Proposed for the Evidence Model spec part; not yet formally written
into the specification itself.

## DR-005 — Certification Classes (Bronze/Silver/Gold) — deferred to backlog (2026-07-07)

Proposed, then explicitly deferred. Unlike evidence levels, tiered
certification classes have not emerged from real practice — both
example releases were each certified as a single pass/fail-style
outcome, not against a tiered maturity model. Per SRCF's own principle
(don't generalize before repeated validation), this stays a backlog
idea in `docs/roadmap.md`, not a v0.1 concept, until there's a real
release where a tiered distinction would have mattered.

## DR-006 — Conformance model (2026-07-07, proposed, structure only)

Conformance will be stated as a measurable claim: "Conforms to SRCF
vX.Y — N/M mandatory requirements, N/M optional requirements," rather
than an unqualified "SRCF compliant." Depends on DR-003 (numbered
requirements) existing first — cannot be made concrete until real
requirements exist to count against.

## DR-007 — The Evidence Package (2026-07-07, proposed, signature artifact)

Proposed as SRCF's most concrete, practically useful artifact: every
certified release produces a standard-shaped evidence directory, so
"send me the SRCF evidence package for release X" means something
consistent regardless of the release or the team. Proposed shape
(domain-organized, per [`domains.md`](../docs/domains.md)):

```
Release_Evidence/
  requirements/
  architecture/
  verification/
  security/
  deployment/
  operations/
  artifacts/
  certification/
  manifest.json
```

This is close to, but not identical to, the actual archive shapes used
for the two example releases (one organized by document type, not
strictly by domain; the other a single record file). Before this
becomes normative, it should be reconciled against what those two real
archives actually contain, rather than specified in the abstract and
imposed on future releases without checking it against the releases
that already exist.

## DR-008 — Editorial Rule ER-001: the standard describes patterns, not product history (2026-07-07)

During the first night of drafting, a specific product name surfaced in
`docs/introduction.md`, `docs/domains.md`, and `docs/roadmap.md` three
separate times, despite an explicit standing instruction to keep the
framework product-independent. Each time, the fix was identical:
replace the specific reference with a description of the release type,
and move anything that needed to stay concrete into `examples/`. See
[`governance.md`](governance.md#editorial-rule-er-001--the-standard-describes-patterns-not-product-history)
for the resulting rule. Recorded here as a decision, not just an
edit, because the pattern repeating three times is itself the evidence
that this needed to become a standing rule rather than a one-time fix.
