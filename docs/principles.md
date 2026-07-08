# SRCF Principles

Named principles, each drawn from a real situation where following it
(or violating it) had a concrete consequence. Principles are listed with
the reasoning behind them, not just the rule, because the reasoning is
what lets you apply them correctly to situations they weren't originally
written for.

## Evidence over confidence

Do not treat "probably fine" as "confirmed." Every finding, gate, and
certification separates:

- **Proven** — what was directly verified with evidence
- **Unverified** — what was not proven, even if believed likely
- **Assumptions** — what is being relied on without direct verification
- **Next Validation** — the specific test or event that would close the
  remaining uncertainty

This is the single load-bearing principle everything else in SRCF
derives from.

## Evidence is a product feature

Most organizations publish claims. SRCF treats the *evidence supporting
a claim* as something worth building and maintaining, not just the claim
itself. A security page that says "we encrypt your data" is a claim. A
security page that says "AES-256-GCM, FIPS 197, verified via
[test/hash/audit]" is evidence. Public claims should be paired with
verifiable evidence whenever practical, and that evidence should be
dated and re-verified at each release, not written once and left stale.

## Phase stability

A completed phase is stable. New ideas improve *future* phases unless
they materially invalidate an approved decision. This is the mechanism
that prevents endless refinement loops: capture a new idea, place it in
the layer it actually belongs to, keep moving forward, don't re-litigate
what's already been decided and verified.

## Single Source of Truth (SSOT)

Any fact cited in more than one place (a price, a feature count, a
version number) should have exactly one authoritative source, with every
other citation deriving from — or automatically checked against — that
source. A number that has to be manually kept in sync across twenty
files *will* drift. A number checked against one file by an automated
tool cannot silently drift without being caught.

## Information Disclosure Principle

Each customer-facing artifact should disclose sufficient information to
accurately communicate capabilities, limitations, and trust — without
exposing unnecessary implementation detail or creating a future accuracy
risk. Two failure modes, not one:

- **Under-disclosure**: vague marketing claims nobody can verify.
- **Over-disclosure**: naming the exact proprietary algorithm, threshold,
  or technology in a way that (a) gives away implementation detail with
  no customer benefit, or (b) makes a claim that stops being true the
  moment the implementation changes.

Prefer describing durable customer-facing properties (transparent,
traceable, reviewable, reproducible) over naming specific technologies —
technologies change between releases; the properties they're chosen to
support usually don't.

## Truthful capability representation

A capability is only "shipped" if it is present and functional in the
artifact a customer actually receives. Advertising a feature that is
disabled, broken, or missing its dependencies in the certified build —
even if the code exists and even if it's planned for a future release —
is a defect in the release, not a marketing nuance. Fix by disabling
with honest "unavailable in this release" language, or by removing the
claim entirely; never by leaving it advertised as working.

## Per-sentence evidence test

Every public claim should answer one of three questions: **What problem
does this solve? How do we know it's true? Where can you verify it?** A
sentence that doesn't answer one of those probably doesn't belong in
released, customer-facing content.

## Certification and Release Decision are separate

Certification is an evidence-based statement that a defined scope meets
its requirements. Release Decision is a deliberate Go/No-Go judgment
made *after* reviewing that certification evidence. Folding these
together lets a passing checklist become a rubber stamp for shipping —
keeping them separate preserves the moment where a human actually
decides, with full information, whether to ship.

## Rollback is part of the release, not an afterthought

A release is not complete until there is a documented, tested way back
to the previous known-good state. This applies as much to a website
deploy (a git tag, a previous Worker version) as to a signed installer
(the previous certified build, retained and hashed).

## The framework governs its own evolution the same way it governs releases

Every requirement in SRCF exists for one of three reasons, and the
specification should say which: it was validated in a real release; it
is derived from repeated engineering practice across more than one
release; or it is explicitly marked as a proposed, not-yet-validated
future enhancement. A framework that asks for evidence-based confidence
from the releases it certifies, while asserting unearned maturity about
itself, is not a framework worth trusting. This applies to every claim
SRCF makes about its own adoption, scope, or authority — not just to the
releases it certifies.
