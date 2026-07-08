# Certification Report Template

Extracted from a real certification statement written for an example
desktop software release (see [`examples/`](../examples/)). Kept
standalone from the working release checklist deliberately — a
certification report should stand on its own even if the working
checklist it was extracted from later gets reused or restructured for
the next release.

```markdown
# [Release Name] — SRCF Certification Record

Standalone certification statement for [release]. Full working detail
lives in [link to the release checklist and any supporting evidence] —
this record is the archival summary, not a replacement for that
evidence.

## SRCF Certification Statement

This release was built/deployed and validated according to the SRCF
release gates. Required gates and their outcomes:

- [Gate name] — [Certified / Certified after fixes / Certified with
  known limitations / Deferred] — [one-line evidence reference]
- [repeat per gate]

## Evidence

- Artifact/deployment identifier: [e.g., a build hash, a deployment
  version ID, a git tag]
- [Any other uniquely-identifying evidence that ties this record to
  the exact thing that shipped, not an earlier or later version of it]

## Closing Status Block

✅ Proven
- [What was directly verified with evidence]

❓ Unverified
- [What was not proven, even if believed likely]

⚠ Assumptions
- [Any assumptions being relied on]

🔜 Next Validation
- [The event, test, or evidence that would close remaining uncertainty]

## Approval

By signing this certification, the approver affirms that they have
reviewed the evidence supporting each required gate and have concluded
that the identified release artifact(s) satisfy the certification
criteria for this release. The signature certifies the release process
and evidence — not that the release is free of all defects. What is
certified: the required gates were completed; the evidence supports the
conclusions; known issues are documented; remaining risks have been
consciously accepted; the artifact/deployment being released is the one
that was tested.

Approved by: ______________________

Date: ______________________

Release identifier: ______________________
```

## Notes on using this template

- The "Approval" language is deliberately precise about what
  certification does and doesn't claim — don't loosen it to something
  that sounds like a guarantee of defect-free software.
- If this is the first release certified under SRCF for a given
  product, note that explicitly — it's real, useful context for anyone
  reading the archive later.
