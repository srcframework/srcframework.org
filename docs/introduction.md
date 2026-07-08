# Introduction to SRCF

The Software Release Certification Framework (SRCF) is a discipline for
deciding when something is actually ready to ship — not when it feels
ready, not when the calendar says so, but when the evidence says so.

## The core problem SRCF solves

Most release processes let confidence be implied. A feature "seems to
work." A page "looks right." A fix "should be fine." SRCF exists because
"probably fine" and "confirmed" are different claims, and treating them
as the same claim is where defects, false advertising, and broken
customer trust come from.

SRCF requires that every release-relevant claim — a finding, a gate, a
certification — separate what was **proven** from what is **assumed**,
**unverified**, or still **open**, explicitly, every time.

## Where this came from

SRCF was not designed in the abstract. It emerged from real release work
on a commercial desktop application, and was then independently applied
to a full website production release. Two different kinds of release
artifacts — a signed executable and a public website — converged on the
same underlying discipline: define expected behavior, verify with
real evidence, document what remains open, get explicit sign-off before
going live, and keep a rollback path.

That convergence — two structurally different release types needing the
same rigor — is the reason this exists as a framework rather than a
one-off checklist.

## What SRCF is not

- It is not a guarantee of defect-free software. Certification means the
  required gates were completed and the evidence supports the
  conclusions reached — not that nothing can go wrong.
- It is not a substitute for judgment. A Release Decision is a
  deliberate Go/No-Go call made *after* certification evidence is
  reviewed — it is not automatic, and it is not something a tool makes
  for you.
- It is not exclusive to code. Anything customer-facing that makes
  claims — a website, a legal document, a support script — can be
  released under the same discipline, because the underlying question
  is always the same: is this claim supported by evidence?

See [`principles.md`](principles.md) for the specific principles this
discipline is built from, and [`certification.md`](certification.md) for
how a certification actually gets done.
