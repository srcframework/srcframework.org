# Engineering Assurance

Engineering assurance is the practice of making confidence in a release
*inspectable* — turning "I believe this works" into "here is the
evidence, here is what it shows, and here is what it doesn't yet show."

It is not documentation. Documentation describes what something is
supposed to do. Engineering assurance is the separate discipline of
proving, with evidence, that it actually does — and being equally
precise about what hasn't been proven yet.

It is not certification. Certification is the *record* — the output of
engineering assurance applied to a specific, scoped release. Engineering
assurance is the ongoing practice; certification is one artifact it
produces.

It is not testing, though testing is one of its inputs. A test suite
that passes is evidence. Engineering assurance is the broader discipline
of collecting evidence across every domain a release depends on (see
[`domains.md`](domains.md)) — not just the domain that happens to be
easiest to automate.

## What engineering assurance actually requires

1. **A precise scope.** You cannot assure "the product." You can assure
   "this specific release, against these specific requirements."
2. **Evidence, not confidence.** See [`evidence.md`](evidence.md) — a
   claim without something a third party could independently check
   behind it is not assurance, it's an opinion.
3. **Honesty about gaps.** A domain with weak evidence should say so
   plainly (see the honesty about the Operations domain in
   [`domains.md`](domains.md)) rather than being smoothed over by an
   otherwise-confident report.
4. **A deliberate decision point.** Evidence doesn't ship anything by
   itself — a person reviews it and decides (see Release Decision in
   [`certification.md`](certification.md)).
5. **A record that outlives the moment.** Engineering assurance that
   exists only in someone's head at the time of shipping isn't
   assurance for anyone who wasn't in the room — it has to be written
   down, in a form someone else could check later.

## Why this is the core of SRCF, not a side effect of it

Most of what a release process produces — checklists, test reports,
sign-offs — are artifacts. Engineering assurance is the practice those
artifacts exist to serve: making sure the confidence behind a release
decision is real, checkable, and honestly bounded, rather than assumed.
Everything else in this framework — the lifecycle, the domains, the
evidence model, certification itself — exists to make engineering
assurance practical and repeatable, not to replace it with paperwork.
