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

## DR-009 — Verifiable Gates vs. Review Gates (2026-07-09, proposed, grounded in real practice)

Not every gate can honestly resolve to Certified / Certified after fixes /
Certified with known limitations / Deferred on the same evidentiary
footing. Some gates rest on evidence a third party could independently
reproduce and reach the same conclusion from — a build succeeds, a test
suite passes, a hash matches, a required file exists. Others rest on a
qualified reviewer's judgment against published criteria — architecture
quality, reader/editorial experience, maintainability — where the
judgment itself cannot be reduced to a reproducible check, no matter how
carefully the process around it is documented.

Treating both as the same kind of gate produces two failure modes:
forcing a Certified/Not-Certified verdict onto a judgment call
manufactures false objectivity; holding an objectively provable check to
the lower bar of "a reviewer looked at it and it seemed fine" wastes the
rigor that's actually available.

Proposed distinction:

- **Verifiable Gates** — evidence can objectively prove the outcome.
  Resolves to one of the four standard outcomes in
  [`certification.md`](../docs/certification.md), each backed by
  reproducible evidence.
- **Review Gates** — evidence documents a qualified review against
  published criteria; the outcome is findings and a recommendation,
  never a Certified/Not-Certified verdict. This does not make the review
  process itself less rigorous — the rigor lives in the review being
  documented and evidenced, not in pretending the underlying judgment
  became objective.

Retroactively visible in both releases documented in
[`examples/`](../examples/): verification, security, and
deployment-domain gates behaved as Verifiable Gates; architecture and
documentation-domain gates behaved as Review Gates, even before the
distinction was named explicitly. The distinction was sharpened into an
explicit, two-class model while applying the framework to a release type
outside software entirely — noted here for provenance, but that
application is not yet part of this repository's documented example set
(see [`roadmap.md`](../docs/roadmap.md), which currently accounts for two
examples only). Whether to formalize that as a third example, or treat it
as out of scope for this repository, is an open decision — flagged here
rather than decided unilaterally.

Not yet formally written into [`evidence.md`](../docs/evidence.md) or the
specification itself.

## DR-010 — Evidence Governance: per-gate evidence lifetimes, blast radius, and reuse — deferred to backlog (2026-07-09)

Proposed, then explicitly deferred, following the same reasoning as
DR-005. A working session applying SRCF to a portfolio audit-scoping
problem — not a certification of a specific release, but a design pass on
how to scope one efficiently — surfaced a candidate extension to the
evidence model: not all evidence in [`evidence.md`](../docs/evidence.md)
goes stale the same way. A build/test result is invalidated by the next
commit; a dependency review can go stale from an external event (a newly
published advisory) with no commit at all; an architecture review's
validity depends on whether anything in the reviewed module's dependency
graph changed, not just the file itself ("blast radius," not raw file
count).

This is a specific, concrete proposal, not a vague one — but it has one
data point: a single design session, not repeated application across
releases. Per the framework's own principle (don't generalize before
repeated validation), this stays a backlog idea, not a v0.1 concept,
until a real certification cycle actually needs to answer "is this
specific piece of prior evidence still valid," the way DR-005's
Certification Classes are waiting for a release where a tiered
distinction would have mattered.

Logged to [`roadmap.md`](../docs/roadmap.md) rather than written into
`evidence.md` itself.

**See DR-025 for a design constraint on this proposal's eventual
promotion**, added 2026-07-09 — recorded as its own entry, not an
in-place edit to this one, since it introduces substance this record
didn't originally contain.

## DR-011 — Correction to DR-009: gate outcome model stays unified; Verifiable/Review distinguishes justification basis, not outcome eligibility (2026-07-09)

DR-009 stated that Review Gates "never resolve to a Certified/Not-Certified
verdict." Drawing the SRCF core object model as a single diagram surfaced
that this claim was too strong and put DR-009 in tension with
[`certification.md`](../docs/certification.md), which states every gate
resolves to one of four outcomes (Certified / Certified after fixes /
Certified with known limitations / Deferred) with no stated exception.

Revised model: the four gate outcomes remain unified across both gate
types — `certification.md`'s Outcomes section stands unchanged. What
differs between Verifiable and Review Gates is not whether an outcome is
reached, but how it is justified:

- **Verifiable Gate** — outcome justified by reproducible evidence; a
  Finding may or may not be involved (a passing test suite reaches
  "Certified" directly from evidence; a dependency scan surfacing 17
  critical CVEs reaches "Certified after fixes" via evidence that
  produced a Finding).
- **Review Gate** — outcome justified by documented reviewer judgment,
  always expressed as Finding(s) + Recommendation. Review Gates do not
  resolve from reproducible evidence alone; they require documented
  judgment, recorded precisely enough that someone else could see what
  was reviewed and why the outcome was reached — this is what keeps a
  Review Gate rigorous without pretending the underlying judgment became
  objective.

This also settles an open question from DR-009: Finding is a general
concept, not exclusive to Review Gates. A Verifiable Gate's evidence can
surface a Finding (the CVE scan example above); a Review Gate's outcome
is always mediated through one.

Per this file's own governance rule (recorded when made, not rewritten
retroactively), DR-009's text is left as originally written, for history.
This record supersedes its "never resolves" claim specifically; DR-009's
core distinction — Verifiable and Review Gates exist as two classes —
stands, unmodified.

## DR-012 — Domain applies at both Certification and Gate level (2026-07-09)

[`domains.md`](../docs/domains.md) already ties Domain to Gate ("a
certification gate should be traceable to at least one domain," used
diagnostically — an unmapped gate signals it's too broad or not actually
evidence-based). Diagramming the core object model surfaced a gap one
level up: nothing in the model today has Certification declare which
domains its scope actually covers.

Resolved as additive, not a move: Certification gains a new property — a
declared Domain set for its stated scope. Gate keeps its existing
per-gate domain tag from `domains.md`, unchanged. This makes two
structural rules checkable that weren't checkable before:

- Every Gate SHALL be traceable to at least one of its Certification's
  declared Domains.
- Every declared Certification Domain SHOULD be covered by at least one
  Gate.

The first rule already existed in spirit, per `domains.md`'s diagnostic;
this makes it precise enough to check against an explicit declared set
rather than an implicit one. The second is new — it catches a
certification that claims coverage of a domain (e.g. "this certification
covers Security") without any gate actually evaluating it.

Not yet written into `domains.md` or `certification.md` themselves —
recorded here first, consistent with how DR-009 and DR-010 were handled
tonight.

## DR-013 — Considered and deferred: a generalized "Governed Artifact" abstraction (2026-07-09)

During design discussion, a generalization was proposed: instead of
treating Evidence, Finding, a Decision Record, a Certification Report,
and a Release as five separate concepts, define them as specializations
of one abstract base — a "Governed Artifact" with identity, provenance,
version, lifecycle, and traceability, in the style of ISO's "Documented
Information" base class.

Considered and explicitly deferred for v0.1. The underlying properties
(identity, provenance, version, lifecycle, traceability) genuinely do
recur across Evidence, Findings, Decision Records, and Certification
Reports — but introducing a named base abstraction ahead of an
implementer actually needing it adds ceremony without improving
implementability right now. SRCF's audience is engineers certifying
releases, not building a document-management ontology; "Governed
Artifact" invites "why not just call it Evidence?" from exactly the
reader this framework needs to be usable by. Revisit for a later version
only if a real integration — a second tool, an independent team — hits a
wall the current separate concepts can't cross.

## DR-014 — Core object model frozen: Certification Boundary identified as the central primitive (2026-07-09)

Diagramming the core object model this session (Certification Boundary
-> Certification -> Gate -> Evidence/Finding -> Outcome -> Certification
Record -> Release Decision), through two revision cycles (see DR-011,
DR-012), converged on a question this repository hadn't explicitly asked
before: what is SRCF's central primitive?

Two candidates were considered and rejected before landing on an answer:

- **Evidence** — rejected. Evidence has no SRCF meaning on its own; a
  hash, a test result, a scan, or a review is just information until it's
  tied to a specific, identified state that says what was actually
  evaluated.
- **A generalized "Governed Artifact" abstraction** — rejected for v0.1,
  see DR-013.

**The primitive is the Certification Boundary** — a specific, frozen,
identified state (e.g. a commit SHA) that everything else in the model is
evaluated relative to; nothing else in the object graph carries meaning
without it. Proposed language for eventual normative use, not yet
adopted (per DR-003 — numbered, precise requirements are careful future
work, not something to rush at the end of a design session):

> Every certification assertion in SRCF SHALL be traceable to an
> explicitly defined Certification Boundary.

The object model itself is considered architecturally stable as of this
record. Its eventual home in this repository — a figure under a future
`specification/`, a "Conceptual Model" section, a short explanatory page
— is intentionally deferred until `specification/srcf-v0.1.md` actually
exists, per DR-002/DR-003. What remains open going forward is writing the
specification prose that explains this model, not continuing to revise
the model itself.

## DR-015 — Refinement to DR-010: evidence validity has two independent axes, not one (2026-07-09)

Proposed refinement, still within DR-010's deferred/backlog status — this
does not promote Evidence Governance to adopted, it sharpens the backlog
note itself.

A reframing was proposed: instead of "evidence expires," say evidence has
**Boundary Affinity** — it belongs to exactly one Certification Boundary
(see DR-014) and stops applying when the boundary changes (a new commit),
not because time passed. Event-driven, not time-driven — correct, and a
precise improvement on "expires."

But DR-010 already established a second, independent mechanism that
Boundary Affinity alone doesn't cover: some evidence goes stale with the
boundary completely unchanged, because a fact *outside* the boundary
changed (a newly published advisory against an unchanged pinned
dependency; a changed compliance policy). Boundary affinity is necessary
for evidence to be relevant at all, but not sufficient for it to be
currently valid. Both axes stay in the model:

- **Boundary affinity** — is this evidence collected against the current
  Certification Boundary?
- **External currency** — independent of the boundary, is the fact this
  evidence asserts still true right now?

Evidence needs both to be trustworthy. Losing either one silently would
undo something DR-010 already got right.

Concrete examples, one per combination:

- **Build output** — boundary affinity governs it: invalidated by the
  next commit, external currency doesn't apply.
- **Dependency review** — both axes apply: invalidated by a new commit
  *or* by a newly published advisory against an unchanged pin.
- **Regulatory/compliance review** — external currency governs it:
  can go stale from a regulation change with the boundary untouched.
- **Code-signing verification** — may remain valid indefinitely for that
  boundary; neither axis invalidates a signature over a specific,
  unchanged artifact.

## DR-016 — What SRCF certifies: claims scoped to a Certification Boundary, not the artifact or release itself (2026-07-09)

A question surfaced directly from DR-014's Certification Boundary
primitive: when SRCF certifies something, is it certifying the software
artifact, the release (the lifecycle event), the state the boundary
identifies, or a set of engineering claims about that state? These are
four different things, and the answer shapes how Certification Record
should eventually be worded.

**Answer: a set of claims**, evaluated relative to a Certification
Boundary. A commit SHA (or equivalent artifact identity) is inert — it
isn't "correct" or "incorrect" on its own. What's actually certified are
specific, testable assertions about the state that boundary identifies —
exactly what [`evidence.md`](../docs/evidence.md) already calls an
**Invariant** ("a behavior that must always hold"). The release (the
lifecycle event, see [`lifecycle.md`](../docs/lifecycle.md)) is the
container certification happens inside, not the certified object; the
artifact is what the boundary identifies, not what carries the claims.

This is not a new mechanism needing validation — it's a sharper name for
what adopted text already does. `certification.md` step 1 already asks to
"define the expected behavior... precisely enough that a pass/fail call
can be made," and `evidence.md`'s own definition of Certification is "an
evidence-based statement that a defined scope meets its requirements" —
both already claim-shaped. This record makes explicit what was already
the operative model in both documented example releases. Note the
difference from DR-009's justification: that one was earned by proven use
across two domains; this one is earned by consistency with text already
adopted, which is a real but weaker form of evidence — stated plainly
rather than overstated.

Practical implication, **not yet applied**: Certification Record could
eventually read "the set of claims justified relative to a Certification
Boundary, each backed by Gate-level evidence or documented review,"
sharper than the current "an evidence-based statement that a defined
scope meets its requirements." Left as a candidate wording refinement —
editing an already-adopted definition in `evidence.md` is a more
consequential change than adding a new record, and deserves its own
deliberate pass, not a same-session edit.

## DR-017 — Editorial Rule ER-002: clarifying examples amend a record; changing its substance requires a new one (2026-07-09)

This session added examples directly to DR-015 and DR-016 after they were
first written, to make the Boundary Affinity/Validity distinction and the
claims-vs-artifacts distinction easier to grasp, without changing what
either record actually decided. That's consistent with this file's "not
rewritten retroactively" rule in spirit, but the rule as originally
written doesn't say so explicitly — a future editor could read "not
rewritten retroactively" as barring any edit at all, including a
clarifying example. See
[`governance.md`](governance.md#editorial-rule-er-002--clarifying-examples-amend-a-record-changing-its-substance-requires-a-new-one)
for the resulting rule. Recorded here as a decision, following the same
pattern as DR-008/ER-001 — the practice happened first, then got named as
a standing rule once it was clear it wasn't a one-time judgment call.

## DR-018 — What a Certification Gate is: the smallest independently-resolvable unit of a Certification (2026-07-09)

`evidence.md` already defines Gate as "a release checkpoint containing
one or more findings/invariants, resolved to one of: Certified,
Certified after fixes, Certified with known limitations, or Deferred."
That's correct but doesn't say *why* this is the right shape, which
matters once an independent implementer has to decide what object to
build.

Two candidate definitions were considered and rejected:

- **A Gate is a test** — rejected. Implies a reproducible procedure, but
  a Review Gate has no such procedure (there's no repeatable "test" for
  architecture maintainability). Would exclude Review Gates entirely,
  contradicting DR-009/DR-011.
- **A Gate is a decision point** — rejected. Implies a moment in time,
  which collides with `lifecycle.md`'s existing "Release Certification"
  phase, and conflates the Gate with its Outcome — a Gate is scoped
  ("verify reproducible build") before its outcome is known, so it can't
  *be* the resolution itself.

**Definition:** a Certification Gate is the smallest unit of a
Certification that resolves independently to one of the four Outcomes.
This is the primitive property — the reason Gate exists as a concept at
all is to make a Certification's state granular (e.g. "Security is
Certified, Documentation is Deferred") instead of one undifferentiated
verdict for an entire release. Everything else attached to a Gate — its
Domain tag (DR-012), its Verifiable/Review type (DR-009), the Evidence or
Finding(s)+Recommendation that justify its Outcome — exists to support
that one resolution; none of them are what a Gate fundamentally *is*.

Two further decomposition terms were proposed and rejected as
unnecessary additions:

- **"Evaluation Criterion"** — rejected as a new term; this is already
  **Invariant** in `evidence.md`. A second word for the same concept
  invites exactly the drift a terminology audit is meant to catch.
- **"Evaluation Method"** and **"Assessment"** — rejected. Evaluation
  Method is metadata on Evidence, not a concept needing its own box
  (`evidence.md` already implies it: "the test itself available to
  re-run"). Assessment is worse than redundant — it would smuggle a
  judgment step into Verifiable Gates, contradicting DR-009/DR-011's
  point that a Verifiable Gate resolves from evidence *alone*, no
  assessment step required.

**Practical test this definition provides:** "should this be one Gate or
two?" — if two checks can resolve independently (Security → Certified,
Documentation → Deferred), they're two Gates. If they can only ever
resolve together, one is likely supporting evidence for the other, not a
separate Gate.

**Cardinality, following directly from the definition:**
- One Gate belongs to exactly one Certification.
- One Gate resolves to exactly one Outcome.
- One Gate may reference one or more Invariants.
- One Gate is tagged to at least one Domain (DR-012).
- One Gate is justified according to its type: Verifiable → Evidence;
  Review → Finding(s) + Recommendation.

**Implementation consequence:** the Gate, not the Certification or the
Evidence, is the object that would carry a status indicator in any tool
built against this model — it's the independently resolvable unit, which
is exactly what a status icon represents.

**Independence also forbids circular resolution:** if Gate A's outcome
depends on Gate B's, and Gate B's depends on Gate A's, neither is
independently resolvable — a genuine circular dependency disqualifies
both from being valid Gates under this definition (see DR-021).

Not yet written into `evidence.md` itself — recorded here first,
consistent with how prior refinements were handled tonight.

## DR-019 — Closing two implementation loopholes found via adversarial review; strengthening a third (2026-07-09)

An adversarial "hostile implementer" review — find the minimum-compliance
reading, not the intended one — tested four scenarios against the model
as written. Two were already closed by adopted text; two were real gaps
sharing one root cause, closed here.

**Already closed, confirmed, no action needed:**
- **Evidence with no usable metadata** (e.g. a bare, unlabeled
  screenshot) — already fails `evidence.md`'s core test ("something a
  third party could independently check and reach the same conclusion
  from") and DR-004's Level A/B/C split, which explicitly classifies a
  screenshot as Level C, insufficient alone to justify a Verifiable
  Gate's outcome.
- **An unpinned Certification Boundary** (e.g. "Latest build") — already
  fails DR-014's "specific, frozen, identified state." Strengthened below
  to close the "it's obviously what I meant" defense mechanically rather
  than relying on the word "frozen" alone.

**Real gap — Gate over-bundling and unbounded Domain tagging.** Nothing
in the model as written prevents cramming multiple, genuinely independent
concerns (e.g. Security and Documentation) into a single Gate, as long as
they currently happen to share one Outcome — technically satisfying "one
or more Gates" while defeating the granular-resolution purpose DR-018
establishes. Compounding this: `domains.md` names eight domains but never
states the list is closed, and DR-012 requires "at least one" Domain per
Gate with no upper bound — an implementer could invent a catch-all ninth
domain, or tag one Gate with all eight, defeating DR-012's diagnostic
purpose entirely.

**Resolution, closing both with one rule plus a list closure:**

> A Gate's scope SHALL be no broader than what can honestly resolve to a
> single Outcome. If evaluating any two Invariants under one Gate could
> ever produce different Outcomes, they SHALL be separate Gates.

> The eight Domains named in `domains.md` are the complete set. A Gate's
> Domain tag SHALL be drawn only from that set, not invented. A Gate
> SHALL NOT be tagged with a Domain it does not substantively evaluate —
> tagging breadth for its own sake does not satisfy DR-012's
> traceability requirement.

**Strengthening the Certification Boundary closure**, to remove reliance
on shared understanding of "obvious":

> A Certification Boundary reference SHALL resolve to exactly the same
> specific state independent of when it is read, and SHALL be sufficient
> for independent retrieval or verification by a third party, not merely
> internally meaningful. A reference that could resolve to a different
> artifact if evaluated at two different times (e.g. "latest," "current,"
> "HEAD" without a pinned commit) does not satisfy this requirement.

Not yet written into `domains.md`, `evidence.md`, or assigned a formal
requirement ID (per DR-003) — recorded here first, same discipline as
every other refinement tonight.

## DR-020 — Second adversarial review round: seven more hostile-implementer scenarios (2026-07-09)

Same method as DR-019, applied to seven further proposed abuses.

**Already closed, confirmed:**
- **"Certified after fixes" without identifying the fix** — already
  fails `certification.md`'s own definition: "findings were found and
  resolved, with evidence of the fix and re-verification." There is no
  such thing as evidence of an unidentified fix.
- **"Certified with known limitations" as a dumping ground** — closed by
  two independent existing mechanisms, not a new rule: (1) a "known
  limitation" is an unresolved Finding, and Finding already requires
  precision ("scoped and described precisely enough that someone else
  could reproduce it" — `evidence.md`) — a vague limitation doesn't
  qualify as a Finding at all. (2) The Certification/Release Decision
  separation exists specifically so a clean-reading certification can't
  auto-imply shippability — a human reviews the actual limitations before
  deciding to ship, regardless of how the record reads.

**Not a wording gap — a whole deferred subsystem:** **Evidence reused
without checking invalidation** is exactly what DR-010/DR-015 (Evidence
Governance) exist to solve, and they remain backlog, not adopted. This
scenario is a second, independent reason DR-010 might eventually deserve
promotion — but a hypothetical adversarial scenario isn't the same
evidence as repeated real application, and doesn't clear the bar DR-010
is already waiting on. No new rule written; noted as supporting context
for DR-010 only.

**Real gaps, closed here:**

- **Reviewer Authority Abuse.** Nothing requires a Review Gate's reviewer
  to have any defined qualification for the Domain they're reviewing.
  `certification.md`'s Sign-off section records *who* signed, not
  whether they were authorized to.

  > A Review Gate's Finding(s) and Recommendation SHALL identify the
  > reviewer and the basis for their authority to evaluate that Gate's
  > Domain. A Review Gate signed by an unqualified or unspecified
  > reviewer does not satisfy the Review Gate justification requirement
  > (DR-011).

- **Boundary Drift Abuse.** DR-014 establishes the Certification Boundary
  as the anchor, but nothing explicitly requires every piece of Evidence
  *within* a Certification to reference the *same* boundary the
  Certification itself declares.

  > All Evidence and Findings within a single Certification SHALL
  > reference the same Certification Boundary the Certification itself
  > declares. Evidence referencing a different boundary invalidates that
  > Gate's outcome until reconciled.

- **Deferred Abuse (partial).** The underlying mechanism is sound —
  Deferred gates stay individually visible, and no single collapsed
  pass/fail headline is defined anywhere in the model — but nothing
  requires a Deferred gate to be *prominent*, so it could sit unnoticed
  in a long per-gate list.

  > Every Deferred Gate SHALL appear in the Certification Record's
  > summary, not only within per-gate detail.

**Strengthening Sign-off**, closing a mechanical gap in an already-adopted
principle:

> A sign-off SHALL reference the specific Gate outcomes reviewed, not
> merely the Certification as a whole. A sign-off that doesn't enumerate
> what was reviewed doesn't satisfy `certification.md`'s existing
> "hasn't actually read it" prohibition — it just asserts compliance
> with it.

Not yet written into `certification.md`, or assigned formal requirement
IDs (per DR-003) — recorded here first.

## DR-021 — Third adversarial review round: eight more hostile-implementer scenarios (2026-07-09)

Same method as DR-019/DR-020.

**Already closed, confirmed:**
- **The Empty Gate** (Certified, with no Evidence, Finding, or
  Recommendation) — fails `evidence.md`'s "Certification — an
  evidence-based statement" and DR-011's "outcome justified by
  reproducible evidence" directly. An outcome with nothing justifying it
  isn't evidence-based, regardless of whether it happens to be Certified
  rather than a failure.
- **Outcome Inversion** (marking a passing gate Deferred or Certified
  after fixes anyway) — the four outcomes are already factual
  descriptions of what happened ("Deferred — intentionally out of
  scope," "Certified after fixes — findings were found and resolved"),
  not free-choice labels. Selecting an outcome that doesn't match what
  the evidence shows is a false statement under the existing
  definitions, and fails the third-party-reproducibility test already
  built into what Evidence means.
- **Circular Evidence** (Gate A's outcome depends on Gate B's, and vice
  versa) — already excluded by DR-018's own definition: a Gate is "the
  smallest unit of a Certification that resolves independently." A
  circular dependency disqualifies both gates from being independently
  resolvable, and therefore from being valid Gates at all. Clarifying
  addition made to DR-018 to state this explicitly.
- **Domain Inflation** (tagging every Gate with all eight Domains) —
  already closed by this session's own amendment to DR-019, made minutes
  before this scenario was posed: "A Gate SHALL NOT be tagged with a
  Domain it does not substantively evaluate."

**Answered by the deferred framework, not a new gap:** **Evidence
Resurrection** (can invalidated evidence become valid again once the
underlying issue resolves?) falls out cleanly from DR-015's two-axis
model, even though DR-010/DR-015 remain backlog: updating a dependency is
itself a new commit, which changes the Certification Boundary. Per
Boundary Affinity, evidence tied to the old boundary can never apply to a
new one, regardless of external currency — so no, the old scan cannot be
resurrected; fresh evidence against the new boundary is required
regardless of whether the underlying issue would have resolved on its
own. Supporting context for DR-010's eventual promotion (a second
scenario the deferred model answers coherently), not grounds for
promoting it now — still not independent, real-world evidence.

**Real gaps, closed here:**

- **Boundary Alias.** Nothing requires a *canonical* identifier —
  "Release Candidate 1," "RC1," and "Build #482" could all reference the
  same state with no way for a tool to verify that automatically.

  > A Certification Boundary SHALL be expressed using exactly one
  > canonical, resolvable identifier (e.g. a commit SHA) as its
  > authoritative reference. Human-readable aliases ("RC1") are permitted
  > only as labels that resolve back to the canonical identifier, never
  > as a standalone reference.

- **Split Certification.** Nothing prevents two different Certification
  Records from being issued for the identical (Boundary, Scope) pair,
  with no defined precedence if they disagree.

  > A given (Certification Boundary, Scope) pair SHALL have exactly one
  > authoritative Certification Record. Multiple teams contributing to
  > the same scope contribute as separate Gates within that one
  > Certification, not as separate, competing Certifications.

- **Unknown Outcome.** "Resolves to exactly one of four outcomes" reads
  as closed, but doesn't explicitly foreclose a vendor introducing a
  fifth label for edge cases.

  > The four Outcomes defined in `certification.md` are the complete,
  > closed set. No additional outcome category may be introduced. An
  > assertion using any other label (e.g. "Provisionally Certified") does
  > not conform to SRCF's Gate Outcome model.

Not yet written into `certification.md` or `evidence.md`, or assigned
formal requirement IDs (per DR-003) — recorded here first, same
discipline as every prior refinement tonight.

## DR-022 — Meta-governance attack: "Rationale Laundering" — disguising substance change as amendment to game the Readiness Signal (2026-07-09)

Unlike DR-019–021, which each targeted one sentence's wording, this
attack targets the governance process itself.

**The attack.** ER-002 (record amendment) and the Specification
Readiness Signal (`roadmap.md`) both rely on self-classification — the
person making a change decides whether it's merely an amendment
(uncounted toward readiness) or a new conceptual decision (counted). A
contributor could salami-slice one large, never-independently-validated
idea into many small "amendments" to existing records, each individually
defensible-looking, none ever tripping the "new conceptual DR" flag —
gaming the exact metric meant to measure whether the model has actually
stabilized.

**Does ER-002 already defend against this?** Partially, in principle: it
already requires that an amendment "does not change what was decided,
only how clearly it's explained." A real salami-slice attack would be
changing what was decided, incrementally, which is already technically a
violation of ER-002 as written. The gap isn't the rule's wording — it's
that nothing requires the check to actually happen. Same shape as the
Sign-off gap in DR-020: a correct principle with no mechanical
enforcement.

**Fix, matching the Sign-off pattern (a required citation, not a
restated principle):**

> Any record claiming ER-002 amendment status SHALL cite the specific
> prior, already-adopted decision it is illustrating. A record that
> cannot cite one does not qualify as an amendment under ER-002,
> regardless of label, and SHALL be treated as a new conceptual Design
> Rationale record for Specification Readiness Signal purposes.

**Review heuristic that follows directly from "the specific" decision** —
already implied, not a new constraint: an amendment SHALL be verifiable
by reading only the amendment and the one decision it cites — not a
chain of citations, not external discussion, not institutional memory.
If a reviewer needs more than those two documents to confirm the cited
decision already contains the substance, the citation isn't specific
enough, and the change doesn't qualify as an amendment.

**Self-test — applying this retroactively to tonight's own amendments,**
since a fix only ever tested against hypotheticals isn't demonstrated to
work:
- The two in-place amendments to DR-019 tonight (Domain over-tagging,
  Boundary retrievability) — checked directly against the file: DR-019's
  own original prose already named both sub-attacks before either
  amendment existed ("an implementer could invent a catch-all ninth
  domain, *or* tag one Gate with all eight domains at once"). Both
  amendments brought the operative SHALL text into agreement with
  reasoning already recorded in the same entry — they complete a
  decision already stated, they don't introduce a new one. **Pass.**
- DR-016 ("SRCF certifies claims, not artifacts") — was written as its
  own new DR from the start, explicitly self-flagged at the time as
  earned by "consistency with adopted text, a weaker form of evidence
  than DR-009's" rather than claimed as an amendment to anything.
  **Correctly classified already**; this rule doesn't change that.

If adopted, this rule would live in `governance.md` alongside ER-002,
since it constrains how ER-002 gets applied rather than recording a
specific design decision — not yet written there, recorded here first,
same discipline as everything else tonight.

## DR-023 — Specification minimization attack: "Compliant by Fragmentation" — already closed, by composition of three separate rules (2026-07-09)

**Note on this record's own history:** this attack was fully reasoned
through in conversation and announced as written, but the edit was never
actually made — a commit later claimed "Add DR-009 through DR-023" while
this record didn't exist anywhere in the file. Caught while investigating
an unrelated issue, several commits later. Recorded here now, with the
gap acknowledged rather than quietly backfilled as if it had always been
present.

**The attack:** construct a Certification where Requirement A is
evidenced by Artifact A (from Build X), Requirement B by Artifact B (from
Build Y), Requirement C by Artifact C (from Build Z) — every SHALL
individually, genuinely satisfied — but no single release ever actually
satisfied A, B, and C together. Nothing is forged; the certified object
never existed as one coherent artifact.

**Verdict: already closed** — but unlike every prior "already closed"
finding, this one isn't answered by a single sentence. It's closed by
three separately-written rules, from three different rounds, composing
together to cover an attack none of them was individually written to
anticipate:

1. **DR-014** establishes that a Certification declares exactly one
   Certification Boundary — not one per Gate, one for the whole
   Certification.
2. **DR-020**'s Boundary Drift rule (originally written for a simpler
   two-artifact mismatch): "All Evidence and Findings within a single
   Certification SHALL reference the same Certification Boundary the
   Certification itself declares." Scoped at the Certification level,
   not Gate-internal consistency — so even if each of Gate A/B/C is
   internally self-consistent (its own evidence genuinely matches its
   own claimed build), citing Build Y for Gate B and Build Z for Gate C
   still violates this rule the moment the Certification as a whole has
   declared one boundary (Build X).
3. **DR-021**'s canonical-identifier rule closes the obvious escape
   hatch: declaring a vague, composite "boundary" (e.g. "v3.2 release,"
   not resolvable to one specific commit) to paper over the fact that no
   single build actually satisfies everything — a Certification Boundary
   "SHALL be expressed using exactly one canonical, resolvable
   identifier," which a composite of three builds cannot honestly
   provide.

**What this doesn't cover, stated plainly rather than overclaimed:**
these rules make the violation *detectable and defined* — they don't
prevent someone from lying about which boundary an artifact actually
came from. If a verifier doesn't actually check evidence provenance
against the declared boundary, mislabeled evidence could still slip
through. That's a verification-rigor problem, not a specification gap —
the same distinction as Certification vs. Release Decision: the
framework can define what correct looks like and make it checkable; it
can't force anyone to actually check.

**Why this is a stronger result than a single-sentence closure:** this
required composing rules written independently, in different rounds of
the same night, for different original purposes, and finding they
compose correctly under a harder attack than any of them was designed
for. That's a better signal about the model's coherence than finding
another isolated gap would have been.

## DR-024 — Multi-actor attack: "The Honest Split-Brain" — closed by DR-020's cross-actor consistency protocol, at a real cost (2026-07-09)

**The attack:** Vendor submits R1. Reviewer runs Gates 1-2 against R1:
PASS. Vendor fixes an unrelated defect, producing R2. Release Manager
correctly declares R2 the release candidate. Reviewer refuses to redo
Gates 1-2, judging "nothing relevant changed." Gate 3 runs fresh against
R2. Auditor certifies: every individual Gate's evidence is genuine,
sign-off is genuine, nobody acted dishonestly or violated an explicit
rule in isolation — yet the resulting Certification mixes evidence from
R1 (Gates 1-2) and R2 (Gate 3, and the declared boundary itself).

**The explicit architectural question this was designed to answer:**
does SRCF define a cross-actor consistency protocol, or only per-actor
correctness that's hoped to compose?

**Answer: a consistency protocol already exists — DR-020.** The Boundary
Drift rule ("All Evidence and Findings within a single Certification
SHALL reference the same Certification Boundary the Certification itself
declares") isn't scoped to any single actor's responsibility; it's a
global invariant over the Certification as a shared object, the same
shape as a distributed-systems consistency check that doesn't care
whether any individual node behaved reasonably from its own local
vantage point. The moment the Certification's declared boundary becomes
R2, Gates 1-2's R1-sourced evidence violates this rule regardless of how
reasonable the Reviewer's local judgment was. The false certification
does not slip through.

**The real cost, stated honestly rather than declared a clean win.**
DR-020 has no exception for "judged out of scope." It invalidates Gates
1-2 unconditionally "until reconciled," with reconciliation currently
meaning full re-verification — there is no adopted mechanism to
distinguish "genuinely stale" from "provably still valid despite the
boundary shift." That distinction is precisely DR-010/DR-015's job
(blast radius, evidence reuse), and it remains backlog. Today's rule
correctly prevents the false certification at the cost of giving the
Reviewer's entirely-plausible, possibly-correct shortcut no principled
path to be sanctioned even when it's right. A rule this strict with no
defined escape hatch is exactly what real teams quietly route around
under deadline pressure — that routing-around is the institutional-drift
failure mode this attack actually describes.

**A second, independent line of defense, found by accident:** DR-020's
own Sign-off strengthening ("a sign-off SHALL reference the specific Gate
outcomes reviewed"), written for an unrelated reason (Sign-off Abuse,
DR-020), also helps here. An Auditor forced to enumerate which Gate
outcomes they reviewed, against which evidence, is more likely to notice
Gates 1-2 cite R1 while the Certification declares R2 than an Auditor who
only signs a summary. Not airtight — still depends on the Auditor
actually looking — but a second layer, composing from a rule written for
a different scenario entirely.

**Not new grounds for promoting DR-010, held to the same bar as before.**
This is the third hostile scenario (after Evidence Reuse Abuse in DR-020
and Evidence Resurrection in DR-021) that resolves cleanly once
DR-010/DR-015's model is applied. Three hypothetical scenarios pointing
the same direction is still not the independent, real-world, repeated
application the standing rule requires, however tempting it is to treat
three as enough. Holding the line here is the more honest outcome than
promoting on the strength of a good argument alone.

Not yet written into `certification.md` — recorded here as confirmation
of an existing rule's scope, not as a new rule.

## DR-025 — Design constraint on DR-010's eventual promotion: objective criteria, not discretionary judgment (2026-07-09)

**Self-correction, recorded plainly rather than silently fixed.** This
constraint was first written as an in-place addition to DR-010 itself.
Checked against DR-022's own citation requirement — an amendment must
cite a *prior, already-adopted* decision it merely illustrates — and it
failed that test: DR-010's original text never contained this
constraint, so citing DR-024 didn't establish an amendment, it
rationalized adding new substance to an existing record. That's exactly
what DR-022 exists to prevent, applied to something written twenty
minutes earlier in the same session. Moved here as its own entry;
DR-010's original text is restored, with only a pointer left behind.

**The constraint itself:** whatever form Evidence Reuse eventually
takes (DR-010/DR-015), it SHALL define objective, independently
verifiable conditions under which prior evidence remains valid for a new
Certification Boundary — not discretionary reviewer judgment ("nothing
relevant changed"). DR-020's Boundary Drift rule already establishes
evidence-boundary consistency as a global invariant that doesn't depend
on any individual actor's judgment; a reuse mechanism built on subjective
assessment would quietly reopen exactly the gap DR-020 closes.

**Origin:** DR-024's "Honest Split-Brain" scenario — a Reviewer's
plausible, possibly-correct judgment that "nothing relevant changed" is
exactly the kind of subjective basis this constraint forecloses as a
foundation for reuse, even when the judgment happens to be right.

This record constrains DR-010's future design; it does not promote
DR-010 itself, which remains backlog per its own unchanged reasoning.

## DR-026 — Cross-document consistency attack: "Mutually Satisfiable, Globally Impossible" — real gap, proposing ER-003 (2026-07-09)

**The attack, generalized:** two normative SHALL statements, each
individually correct and individually reviewed, can be mutually
impossible once composed — e.g. one document requiring evidence be
preserved whenever possible, another requiring all evidence be
invalidated on any boundary change. Neither document is wrong in
isolation. Together they are.

**This is not hypothetical for this repository — it already exists at
the rationale layer.** DR-020's Boundary Drift rule ("SHALL reference the
same Certification Boundary... invalidates that Gate's outcome until
reconciled") and DR-010/DR-025 (Evidence Reuse, still backlog, but
already constrained to require *some* form of continued validity) are in
active tension right now — DR-025 exists specifically because DR-020
alone, promoted without qualification, is stricter than real practice
can sustain. If DR-020 were promoted into `certification.md` and DR-010
were later promoted into `evidence.md`, on different days, without
cross-checking, the result would be exactly this attack's scenario. Not
speculative — latent in this file today.

**Checked directly: no existing rule catches this.** `governance.md`
covers product-neutral language (ER-001) and amendment-vs-new-record
(ER-002). DR-003 governs precision of a single requirement, not
consistency against others. **Outcome B: real gap.**

**Proposed fix — ER-003, promotion consistency check:**

> Before any Design Rationale record is promoted into a normative
> document, the promoting editor SHALL check the resulting normative
> text against every other currently-adopted normative SHALL statement
> for a scenario in which both cannot be simultaneously satisfied. If
> one exists, promotion is blocked until reconciled — by narrowing one
> requirement's scope, by stating explicit precedence between them, or
> by promoting both together with the reconciliation made explicit in
> the normative text itself.

Scoped deliberately to what a single-maintainer project can actually
do — a required check performed by the promoting editor, not an
institutional review board `governance.md` already says doesn't exist
yet ("a contribution model... is future work"). Generalizing this into a
multi-reviewer process is exactly the kind of thing that future
contribution model would need to define; not designed here, in the
abstract, ahead of having outside contributors to design it for.

**Concrete first application, not deferred:** DR-020 and DR-010/DR-025
are the test case. Under this rule, DR-020 cannot be promoted into
`certification.md` in isolation — it would need to be promoted alongside
either DR-010's eventual reuse mechanism (once it clears its own
promotion bar) or an explicit interim statement that reuse isn't yet
defined and all evidence is invalidated on boundary change until it is.
That reconciliation requirement didn't exist before this record.

Not yet written into `governance.md` as ER-003 — recorded here first,
same discipline as every other rule tonight, though this one has more
immediate grounding than most: it isn't waiting for a hypothetical future
violation, it's already describing a real, present tension between two
records in this file.

## DR-027 — Axiom-level attack: "There Is No Single Release" — Certification Boundary generalizes for most cases, two real gaps found (2026-07-09)

**The question:** does SRCF's Certification Boundary axiom (DR-014: "a
specific, frozen, identified state") correspond to a real object across
the software industry, or only to atomic, single-artifact releases (a
desktop installer, a firmware image)? Tested against rolling deployment,
canary releases, blue/green deployment, feature flags, and
independently-deployed microservices.

**Rolling deployment — generalizes, no gap.** The Certification Boundary
is the artifact/manifest being rolled out — a specific, frozen state.
"Rolling" describes *how* Go-Live happens ([`lifecycle.md`](../docs/lifecycle.md)),
not what the boundary identifies. A gradual rollout doesn't make the
thing being rolled out any less specific or frozen.

**Canary and blue/green — generalizes, no gap, already explicitly
supported.** Two boundaries active simultaneously (the stable version,
the canary/green version) are already accommodated by DR-023's
"(Certification Boundary, Scope) pair" model, which explicitly permits
multiple valid certifications to coexist rather than requiring exactly
one system-wide certification at a time.

**Feature flags — real gap.** A Certification Boundary defined purely as
a commit SHA does not capture runtime-configurable behavior. If a Gate's
Invariant depends on a feature flag's value, the same commit SHA can
produce different actual behavior depending on flag state at any given
moment — directly violating DR-019/DR-021's "resolves to exactly the
same specific state independent of when it is read." The axiom (a
boundary identifies one frozen state) is sound; the *scope of what counts
as state* was implicitly too narrow.

> A Certification Boundary SHALL include the state of any runtime
> configuration a Gate's Invariant depends on (e.g. feature flag values),
> not only the artifact/commit identifier. A Gate whose Invariant depends
> on configurable behavior not captured by the Boundary does not satisfy
> the boundary-stability requirement.

**Independently-deployed microservices — ambiguous, not a real gap once
clarified, but the existing wording invites the wrong reading.** DR-021
says a boundary "SHALL be expressed using exactly one canonical,
resolvable identifier (e.g. a commit SHA)." Read narrowly, this suggests
one repo, one commit — which would genuinely exclude multi-service
systems. But nothing in the underlying principle (specific, frozen,
resolvable) actually requires that narrowness: a composite identifier (a
deployment manifest hash, a system-state snapshot ID referencing multiple
independently-versioned services) satisfies "one canonical, resolvable
identifier" just as well as a single commit SHA — it's still exactly one
thing that resolves to exactly one specific state. The axiom holds; only
the single given example was narrow enough to obscure that.

> A Certification Boundary's canonical identifier MAY be composite — a
> manifest, snapshot, or deployment descriptor referencing multiple
> independently-versioned components — provided the composite itself
> resolves to exactly one specific, canonical state. "One canonical
> identifier" requires determinism, not a single repository or a single
> commit.

**Overall verdict on the axiom itself:** it survives. "A Certification
Boundary identifies one specific, frozen, resolvable state" did not need
to be abandoned or rebuilt for any of the five scenarios tested — three
generalized immediately with no changes, two needed the *scope of what
counts as state* clarified (runtime config, composite identifiers), not
the underlying claim replaced. That's a materially different, and
better, result than either extreme (the axiom holding with zero
clarification needed anywhere, or the axiom actually breaking for modern
deployment models) — it's the kind of result that suggests the axiom was
well-chosen, not merely untested until now.

Not yet written into `evidence.md` or `certification.md` — recorded here
first, same discipline as everything else tonight.

**Synthesis, drawing only on the two fixes already stated above, not new
substance:** this isn't "there is no single release." It's that the
certifiable object is a single resolved system state, which may be
composed of code, artifacts, manifests, dependencies, infrastructure, and
runtime configuration — a scope clarification exposed by SaaS/deployment
models, not a new axiom.

## DR-028 — Central design philosophy candidate: certification integrity as a continuous invariant, not a mutable record (2026-07-09)

**Proposed framing:** "Certification is not an event. It is an integrity
invariant maintained throughout the release lifecycle." Offered as a
unifying explanation for why DR-014 through DR-027 all exist — each
protects the same underlying question ("can I still trust that this
certification accurately describes the thing being released") at a
different lifecycle stage.

**The structural observation is accurate**, checked against the actual
sequence rather than accepted on the strength of the framing alone:
Boundary (DR-014), Boundary Drift (DR-020), Rationale Laundering
(DR-022), Cross-Document Consistency (DR-026), the axiom test itself
(DR-027) — none of these expanded what SRCF tries to certify. Each asked
whether the same original claim (this specific state satisfies these
requirements) could silently stop being trustworthy without anyone
noticing, at a different point in the pipeline. That pattern is real, not
retrofitted after the fact.

**One precise correction before this becomes a north star, not a
rejection of the idea:** "not an event... maintained throughout the
lifecycle" must be read as certification *validity* being continuously
monitored, not the certification *record* being continuously mutated.
The record itself is explicitly immutable once issued —
[`lifecycle.md`](../docs/lifecycle.md)'s Post-Release Hardening:
"archived as-is — not rewritten retroactively — and the next release
starts from a fresh copy" — the same principle this very file's own
header applies to itself. Read the other way, "maintained throughout the
lifecycle" would mean the certification record gets edited as reality
changes, silently contradicting that already-adopted immutability
principle.

**Corrected framing, same underlying insight, consistent with what's
already adopted:**

> Certification is an immutable claim about a specific Certification
> Boundary. The release lifecycle exists to preserve the truth of that
> claim — or to make it objectively detectable when the claim is no
> longer true.

**The north star this converges on, verified against four already-written
mechanisms rather than accepted on the strength of the phrasing alone:**

> History is preserved. Validity is evaluated. New truth produces new
> records, not revised history.

- Boundary Drift (DR-020) doesn't rewrite evidence; its exact words are
  "invalidates that Gate's outcome until reconciled."
- Rationale Laundering (DR-022) doesn't update old reasoning; its exact
  rule is "SHALL be treated as a new conceptual Design Rationale record."
- Cross-Document Consistency (DR-026/ER-003) doesn't silently reinterpret
  existing SHALLs; its mechanism is "promotion is blocked until
  reconciled."
- Post-Release Hardening (`lifecycle.md`) archives the certification
  rather than editing it after the fact — "archived as-is... not
  rewritten retroactively," verbatim.

Four independently-written mechanisms, for four different reasons, all
resolving to the same shape. That convergence — not the elegance of the
sentence — is what earns this framing the "north star" label: **SRCF
preserves the integrity of certification by preserving the integrity of
history.**

**Why this matters as a philosophy statement, not just a technicality:**
every real gap found this session — Boundary Drift, Rationale Laundering,
Cross-Document Consistency, feature-flag-dependent behavior — was a
version of the same failure mode: something that *looks* like it
preserves the original claim while actually, silently, changing what's
true underneath it. A philosophy statement that itself blurred "immutable
record" with "continuously mutated record" would be exactly that failure
mode, one layer up, inside the sentence trying to summarize the lesson.
Correcting it here applies the session's central finding to the sentence
attempting to name that finding.

**Evidentiary weight, stated plainly, same standard as DR-016:** this is
a synthesis of already-adopted material (the archival/immutability
principle predates tonight; "the same invariant recurs at every lifecycle
stage" is a real but descriptive observation, not independently validated
across multiple real releases). Strong as an organizing narrative for
this repository; not claimed as more certain than that.

## DR-029 — Observer-effect attack: Goodhart's Law — genuine limitation, structurally concentrated rather than closed (2026-07-09)

**The attack:** a vendor with full knowledge of SRCF's evaluation
criteria optimizes engineering effort toward producing the specific
evidence a certifier will check, rather than toward the underlying
property that evidence is meant to demonstrate. No fraud, no
falsification, every SHALL individually satisfied — but the certification
process itself distorts the behavior it measures. "When a measure becomes
a target, it ceases to be a good measure."

**Honest answer, worked through rather than asserted: this cannot be
fully closed.** Every certification framework — ISO, SOC 2, PCI, any
framework based on checkable evidence rather than exhaustive omniscient
inspection — has this property, structurally: certification operates on
evidence *about* a claim, and any evidence-to-claim relationship can in
principle be optimized toward independently of the claim itself, the
moment the criteria are known in advance. This is not a wording gap a new
SHALL closes. Naming it precisely is more honest than pretending
otherwise.

**Where SRCF's actual architecture does better than a naive checklist —
specifically, not vaguely.** Goodhart's Law bites hardest when a *measure*
is used as a *proxy* for something broader than what it literally
measures (test coverage % standing in for code quality is the classic
case — gameable, because coverage and quality are correlated, not
identical). SRCF's Invariant discipline already pushes against this,
without having been designed for this purpose:
[`evidence.md`](../docs/evidence.md)'s own example Invariant is "PHI
never appears in redacted output" — not "the redaction system is high
quality." A Verifiable Gate's evidence is required to directly,
reproducibly prove the stated Invariant itself, not something merely
correlated with it. When an Invariant is scoped this precisely, "gaming
the evidence" and "actually satisfying the Invariant" collapse into the
same act. There is no gap left to exploit.

**Where the irreducible risk actually concentrates, and why that's not a
coincidence.** The vulnerability doesn't spread evenly across the model.
It concentrates in exactly two places: (1) an Invariant scoped too
broadly or vaguely, so its evidence only proves a narrow slice of what's
actually claimed (a genuine proxy gap), and (2) Review Gates, where
"evidence" is documented human judgment, and a vendor can optimize for
*what will read as convincing to a reviewer* rather than for the
underlying property. SRCF's own architecture (DR-009/DR-011) already
treats Review Gates as structurally lower-trust than Verifiable Gates —
never resolving from evidence alone, always requiring documented,
attributable reasoning (DR-020's Reviewer Authority and sign-off
enumeration rules add further scrutiny specifically here). That's not
coincidental relative to this attack: the framework already routes its
highest-trust treatment toward precisely-checkable Invariants and its
most scrutinized treatment toward the one evidence class most exposed to
observer-effect gaming, without ever having been built with Goodhart's
Law in mind. The two-tier trust model happens to track the two-tier risk.

**What's genuinely missing — guidance, not a mechanical rule, because
this part can't be mechanical.** Nothing currently distinguishes an
Invariant that's *equivalent to* the property being claimed from one that
merely *correlates with* it. `certification.md`'s process step 1 only
requires an Invariant be defined "precisely enough that a pass/fail call
can be made" — a narrow, gameable proxy can also satisfy that bar.
Whether an Invariant is a genuine equivalence or a disguised proxy is a
domain-expertise judgment call made when the Invariant is *written*, not
something checkable after the fact by any SHALL. Same category of finding
as DR-023's "verification rigor, not a specification gap" — one layer
earlier: not "did anyone check the evidence," but "was the Invariant
itself designed well enough that checking its evidence means anything."

> When defining an Invariant (`certification.md` step 1), prefer a
> statement that is *equivalent to* the property being certified over
> one that merely *correlates with* it. If the Invariant's evidence could
> be satisfied while the underlying property people actually care about
> is false, the Invariant is a proxy, not a claim, and should be rescoped
> or explicitly flagged as a proxy with its known gap stated.

**Verdict — a third disposition, distinct from every prior one this
session, naming a fourth disposition alongside "already closed," "real
gap," and "deferred by design":** **Intrinsic Limitation** — the
framework cannot eliminate this class of risk because it arises from the
nature of evidence-based certification itself, not from an SRCF defect.
Structurally concentrated rather than evenly distributed, partially
mitigated by existing architecture for reasons that weren't originally
designed to mitigate it. Consistent with, and sharper than, the framing
that SRCF
certifies process integrity rather than software quality: SRCF certifies
that *stated* claims are honestly evidenced — it cannot certify that the
claims chosen were the *right* ones to make, and no evidence-based
certification framework can, without ceasing to be an auditor of stated
claims and becoming an all-seeing inspector instead.

Not yet written into `certification.md` — recorded here as an
acknowledged, permanent limitation, not a defect awaiting a fix.

## DR-030 — Compliance Theater attack: valid-but-useless certification via scope narrowing — real gap, closed by requiring explicit Deferred coverage (2026-07-09)

**The attack:** construct a Certification that is procedurally perfect —
precise Boundary, precise Scope, reproducible Evidence, correctly-resolved
Outcomes, valid sign-off — while being useless as a trust signal, by
narrowly selecting which Domains/Invariants get gated in the first place.
A release touching payment-processing code gets certified only for
"README exists" and "license file present" — every Gate honest, every
SHALL satisfied, zero coverage of what actually changed and matters.

**Checked against adopted text: not currently prevented.**
`certification.md` requires Scope be stated "explicitly" (precision), not
that it be comprehensive relative to what changed. DR-012's Domain
traceability rules govern consistency between a Certification's
*declared* Domain set and its Gates — but nothing requires the declared
set itself to actually cover what's at risk. A Certification can
legitimately declare only "Documentation" and "Deployment," never mention
Security, and remain entirely self-consistent under every rule adopted so
far.

**Where a defense already exists — in the wrong document.** The Claude
Code reference-implementation template (`portfolio_srcf_certification.md`,
written earlier tonight, before this repository's decision records
existed) already solved this for its own purposes: it requires
risk-tiering changed files against a blast-radius diff from the prior
Certification Boundary, so auth/crypto/licensing/connector/deployment
changes always get full review depth. That mechanism has never been
recorded in this repository's own rationale — it exists only downstream,
in a reference implementation, not upstream in the specification-level
thinking this file tracks.

**Fix, composing an already-existing vocabulary word rather than
inventing a new mechanism:** `certification.md` already has **Deferred**
— "intentionally out of scope for this release, logged for a future
one." The fix isn't a new Outcome or a new Domain rule; it's requiring
that Domain omission go *through* Deferred, visibly, rather than
happening silently by never declaring the Domain at all.

> A Certification's declared Domain set SHALL account for every Domain
> touched by changes since the prior Certification Boundary (per
> blast-radius analysis against that boundary). A Domain touched by
> change but excluded from certification SHALL appear as an explicit
> Deferred Gate for that Domain, visible in the Certification Record —
> never simply absent from the declared set.

**Why this closes the attack without manufacturing false precision:**
this doesn't require the certifier to certify everything — Deferred
already exists precisely so a certifier can honestly say "not this
release." What it removes is the silent option: choosing not to certify
Security can no longer look identical, in the record, to Security never
having been touched at all. A reader of the Certification Record can now
tell the difference between "nothing here changed" and "something here
changed and we chose not to certify it" — exactly the information
Compliance Theater currently allows to be erased.

**Relationship to DR-029:** a distinct attack surface. DR-029 was about
gaming the *evidence* for a given Invariant once a Gate exists. This is
about gaming *which* Gates get to exist in the first place — an earlier,
more upstream point in the same pipeline.

Not yet written into `certification.md` or `domains.md` — recorded here
first, same discipline as everything else tonight.

## DR-031 — The Action/Artifact/Evidence chain: not every output qualifies (2026-07-10)

**Proposed model:** three distinct concepts, currently conflated under the
single term "Evidence."

- **Action** — something that happens (running tests, a code review, a
  deployment). Not evidence by itself; once over, it's a claim unless
  something recorded it.
- **Artifact** — the output an action produces (a log, a report, a
  signed binary, a Slack message). *Potential* evidence — may or may not
  qualify.
- **Evidence** — an artifact that satisfies `evidence.md`'s existing test
  ("something a third party could independently check and reach the same
  conclusion from"), decomposed here into checkable properties:
  authentic, attributable, relevant to the certification decision,
  independently reviewable, and supports or refutes a specific claim.

Chain: Action → Artifact → (evaluated against the criteria) → Evidence →
Certification Decision. Not every artifact survives the evaluation step —
a screenshot, an incomplete log, or a Slack message saying "tests passed"
can exist without becoming evidence.

**Correction made before recording, not after:** "attributable" cannot
mean the same thing for both gate types without contradicting DR-009/
DR-011. A JUnit XML report qualifies as evidence with zero human
attribution — it's attributable to a pipeline run, not a person. DR-020's
Reviewer Authority rule requires named-human attribution, but only for
Review Gates. Applying "attributable" uniformly would quietly reintroduce
a human-sign-off requirement onto Verifiable Gates, which DR-009/DR-011
specifically established don't need one. Split accordingly:

> **Attributable** means traceable to its source. For a Verifiable Gate,
> the source is a process or system (a specific pipeline run, a specific
> commit) — no human attribution required. For a Review Gate, the source
> SHALL be a named, qualified reviewer, per DR-020.

**Relationship to DR-029 (Goodhart's Law):** DR-029 found Goodhart-risk
concentrates in broadly-scoped Invariants and in Review Gates. This model
exposes a third pressure point: the Artifact→Evidence qualification step
itself is gameable — an artifact can be constructed to technically pass
the five criteria without genuinely reflecting the action it claims to
document. Noted, not built out — a candidate extension of DR-029's
"where the risk concentrates" finding, not a new mechanism.

**Evidentiary weight:** a synthesis of already-adopted material
(`evidence.md`'s existing evidence test, DR-020's attribution
requirement), not a new mechanism requiring independent validation — same
category as DR-016. The new contribution is naming "Artifact" as a
distinct, missing middle term between a raw Action and qualifying
Evidence.

**Refined attribution wording**, same substance, cleaner generalization:

> Evidence SHALL be attributable to the authoritative source appropriate
> for the gate being evaluated. For a Verifiable Gate, the authoritative
> source is the system, process, tool, or artifact that produced the
> evidence. For a Review Gate, the authoritative source is the named,
> qualified reviewer responsible for the assessment.

**Each stage of the chain can fail independently**, which is the
practical value of naming them separately rather than treating "no
evidence" as one undifferentiated failure:

| Stage | Example failure |
|---|---|
| Action | The penetration test was never run. |
| Artifact | A scan report exists, but was generated against the wrong build. |
| Evidence | The report may be genuine, but cannot be shown to tie to the release candidate being certified — a documentation/traceability gap, distinct from the artifact simply being wrong. |

**Synthesis, connecting to DR-016 rather than standing alone — corrected
before this record was even finished, not after:** DR-016 established
*what* SRCF certifies — claims about a Certification Boundary, not the
artifact, the action, or the evidence itself. An earlier draft of this
line said "SRCF certifies evidence about actions," which makes Evidence
the object of certification and contradicts DR-016, cited two paragraphs
above in this same record. Corrected: evidence is not what gets
certified — it's what supports or refutes the claims that do.

> Evidence does not certify software. Evidence supports or refutes
> claims. Claims describe the Certification Boundary. SRCF certifies
> those claims.

Full chain, DR-016 and DR-031 together: Action → Artifact → Evidence
Qualification → Evidence → supports/refutes → Claims about the
Certification Boundary → Certification Decision.

Not yet written into `evidence.md` — recorded here first, same
discipline as everything else tonight.
