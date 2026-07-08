# Release Checklist Template

Generic template, extracted from two real checklists actually used
under SRCF: a signed desktop software release and a production website
promotion (see [`examples/`](../examples/) for the source material).
Copy this file per release, fill in the scope-specific items per
domain, and don't remove domains that don't apply — mark them
explicitly not-applicable instead, so a reader can tell "skipped" from
"not relevant."

```markdown
# [Release Name] — Release Checklist

**Scope:** [precisely what is being released — a build, a deployment,
a specific promotion. "The website" is too broad; "production
promotion of X, replacing Y" is a real scope.]

## Requirements
- [ ] [What this release is supposed to do, verified against the
      actual requirement source — not from memory]

## Architecture
- [ ] [Structural decisions this release depends on are documented and
      still accurate]

## Engineering
- [ ] [Implementation complete against Requirements]
- [ ] [No known TODO/stub markers remaining in shipped content]

## Verification
- [ ] [Test/QA coverage complete, with evidence — not "should be fine"]
- [ ] [Any automated linter/checker run clean, in strict mode if
      available]

## Security
- [ ] [Threat-relevant items for this release type — e.g., no secrets
      in source, encryption verified, access control checked]

## Documentation
- [ ] [User/operator-facing docs current and accurate]
- [ ] [Legal/compliance docs (if applicable) current and consistent
      with what's shipping]

## Deployment
- [ ] [Staging/production (or equivalent) environments correctly
      isolated]
- [ ] [Any deploy-time secrets/credentials set correctly — verify by
      checking the actual target, not assuming the command succeeded]
- [ ] [Rollback path identified and documented before Go-Live]

## Operations
- [ ] [Post-deploy smoke test performed against the live artifact, not
      an intermediate build]
- [ ] [Critical customer-facing workflows verified end-to-end]

## Sign-off

- **Verified by:** ______________________
- **Date:** ______________________
- **Result:** ☐ APPROVED FOR PROMOTION  ☐ BLOCKED (see notes)
- **Notes:** ______________________
```

## Notes on using this template

- Every unchecked box at sign-off time should be either checked, or
  explicitly moved to a "known open items, non-blocking" section — not
  silently ignored.
- Items that can't be verified by whoever's filling out most of the
  checklist (e.g., a human needs to click through something, or an
  automated agent has no browser tool) should say so explicitly, rather
  than being left ambiguous about who verified what.
- This template assumes the eight domains from
  [`../docs/domains.md`](../docs/domains.md). If a release genuinely
  doesn't have an Operations concern (e.g., a one-time document
  publication with no live system), mark that domain N/A with a
  one-line reason, don't delete the section.
