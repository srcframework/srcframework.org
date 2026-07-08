# Evidence Domains

Domains and lifecycle answer different questions:

- **Domains** answer *what* evidence is being evaluated.
- **[Lifecycle](lifecycle.md)** answers *when* certification activities
  happen, as a release moves toward Go-Live.

Domains don't necessarily happen in a strict order, and evidence
accumulates across them throughout development — a release can have
strong Verification evidence and thin Documentation evidence at the
same point in time, and certification should say so plainly rather than
average them into one vague "mostly ready."

## The eight domains

- **Requirements** — what the release is supposed to do, and for whom.
- **Architecture** — the structural decisions the release depends on.
- **Engineering** — the implementation itself.
- **Verification** — testing, QA, regression coverage, real-corpus
  validation — proof the implementation does what Requirements said it
  should.
- **Security** — threat model, data handling, access control, and
  (where applicable) compliance posture.
- **Documentation** — what a user, operator, or auditor can actually
  read to understand the release.
- **Deployment** — how the release actually gets from "built" to "live,"
  including environment isolation (e.g., staging vs. production) and
  secret/credential handling.
- **Operations** — what happens after Go-Live: monitoring, rollback
  readiness, and the handling of issues found post-release.

## A note on evidence strength, per domain

Not every domain has been exercised with equal rigor yet. As of this
writing, Requirements, Architecture, Engineering, Verification,
Security, Documentation, and Deployment all have direct, real evidence
behind them from both example releases documented in
[`examples/`](../examples/) (a signed desktop application release and a
production website release). Operations is the domain with the
thinnest evidence so far — rollback paths were documented and Go-Live
verification was performed on both releases, but sustained post-release
monitoring hasn't yet been exercised long enough to generalize a strong
Operations practice from it. This gap is noted here deliberately, per
the framework's own evidence-first principle: don't claim a domain is
well-established until it has been.

## Applying domains to a certification

A certification gate should be traceable to at least one domain. If a
gate doesn't clearly map to a domain, that's usually a sign the gate is
either too broad (should be split) or isn't actually about verifiable
evidence (and may not belong in a certification at all).
