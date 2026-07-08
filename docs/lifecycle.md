# The SRCF Release Lifecycle

Eight phases, derived from real release work — not designed in the
abstract and then applied. Every phase here was actually walked through
on at least one real release before being written down as the standard.

```
Engineering Complete
        |
        v
RC Code Freeze
        |
        v
Release Certification
        |
        v
Release Decision
        |
        v
Release Build
        |
        v
Release Validation
        |
        v
Go-Live
        |
        v
Post-Release Hardening
```

## Engineering Complete

All planned features/content for the release are implemented. Not yet
frozen — this is the point where scope is considered done, prior to
certification review.

## RC Code Freeze

The candidate is frozen. No further changes without restarting
certification for whatever changed. This exists specifically to prevent
"squeeze in one small improvement" after evidence has already been
collected for a specific artifact — any change after freeze invalidates
the evidence collected against the pre-change state.

## Release Certification

Every required gate is verified against the *frozen* candidate, with
evidence — not against an earlier or intermediate build. Each gate
resolves to one of four outcomes: Certified, Certified after fixes,
Certified with known limitations (documented), or Deferred (explicitly
out of scope, not silently dropped).

## Release Decision

A deliberate Go/No-Go judgment made *after* reviewing certification
evidence — deliberately kept separate from certification itself so a
passing checklist can't quietly substitute for an actual decision.
Conditions can attach here ("GO WITH CONDITIONS") that must clear before
the next phase.

## Release Build

The actual shipping artifact gets built from the frozen, certified
source: signed, packaged, or deployed. Order matters — signing/packaging
happens on the frozen candidate, not before freeze, since any change
after signing invalidates the signature.

## Release Validation

The *packaged artifact itself* — not an intermediate build — gets a
final validation pass (a fresh-VM smoke test for software; a live smoke
test against a staging deployment for a website). This is what a
customer actually receives, so it's what gets validated, not a stand-in
for it.

## Go-Live

The artifact is published / the deployment is promoted to production.
Requires a documented rollback path to exist *before* this phase, not
improvised after something breaks.

## Post-Release Hardening

Known, deferred, non-blocking issues get tracked for the next release
cycle. The roadmap and certification report from this release are
archived as-is — not rewritten retroactively — and the next release
starts from a fresh copy, not an edited version of the last one.

## Applying this outside software builds

The lifecycle names ("RC Code Freeze," "Release Build") read
software-specific, but the underlying shape — freeze, certify, decide,
build, validate, go-live, harden — applies to any release-like event:
a website promotion, a legal document publication, a major
configuration change to production infrastructure. See
[`domains.md`](domains.md) for how the same lifecycle maps onto
different kinds of releases.
