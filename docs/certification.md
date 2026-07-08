# Certification

Certification is an evidence-based statement that a defined scope meets
its requirements. It is deliberately **not** the same thing as a
decision to ship — see [Release Decision](#certification-vs-release-decision)
below.

## What gets certified

Anything with a defined scope and verifiable requirements: a software
release, a specific feature, a website promotion, a security posture, a
legal document review. The scope must be stated explicitly — "the
website" is too broad; "the production promotion of website_v2,
replacing website" is a real scope.

## The certification process

1. **Define the expected behavior.** What does "correct" mean for this
   scope, precisely enough that a pass/fail call can be made?
2. **Trace the relevant path.** Read the actual code, configuration, or
   deployment path involved — not a recollection or assumption of how
   it works.
3. **Fix only the scoped issue**, if a finding requires a fix. Scope
   creep during certification muddies what was actually verified.
4. **Verify with direct evidence.** See [`evidence.md`](evidence.md).
5. **Document what was proven.**
6. **Document what remains unverified.**
7. **Avoid overstating root cause** unless it's separately proven.
8. **Freeze before final certification, build, or signing** (see
   [`lifecycle.md`](lifecycle.md)).
9. **Validate the packaged/deployed artifact itself**, not an
   intermediate build.
10. **Archive the certification report as release evidence.** Don't
    rewrite it retroactively — start the next release from a fresh
    copy.

## Outcomes

Each gate within a certification resolves to exactly one of four
outcomes:

- **Certified** — no significant findings.
- **Certified after fixes** — findings were found and resolved, with
  evidence of the fix and re-verification.
- **Certified with known limitations** — acceptable for this release,
  documented explicitly, not silently accepted.
- **Deferred** — intentionally out of scope for this release, logged
  for a future one.

A gate that can't honestly be placed in one of these four categories
usually means the scope wasn't defined precisely enough in step 1.

## Certification vs. Release Decision

Certification says: *here is the evidence, and here is what it shows.*
Release Decision says: *given that evidence, do we ship?*

These are kept as two separate, sequential acts specifically so that a
completed checklist can't quietly substitute for a real decision. A
certification can be entirely "Certified after fixes" and "Certified
with known limitations" across every gate, and the Release Decision can
still reasonably be "GO WITH CONDITIONS" or even "NO GO" — the
certification doesn't make that call, a person does, after reading it.

The Release Decision belongs to whoever has the authority to accept the
risk of shipping — for a solo-founder release, that's the founder,
explicitly, not whichever tool or agent produced the certification
evidence. Certification can be assisted by automation; the Release
Decision should not be delegated to it.

## Sign-off

A certification record ends with an explicit sign-off block: who
verified it, when, and the result. Leaving this blank until a human
actually reviews and signs is intentional — a certification the
approver hasn't actually read is not a certification.
