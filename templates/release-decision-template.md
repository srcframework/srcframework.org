# Release Decision Template

Extracted from a real, distinct artifact used in an example desktop
software release (see [`examples/`](../examples/)) — kept separate from
the certification report deliberately, per
[`../docs/certification.md`](../docs/certification.md#certification-vs-release-decision):
certification is evidence, Release Decision is the judgment made after
reading it.

```markdown
# [Release Name] — Release Decision

**Release:** [name/product]
**Version:** [version identifier]

## Decision

☐ Approved
☐ Approved with Conditions
☐ Deferred
☐ Rejected

## Rationale

[Why this decision, given the certification evidence — even a short
paragraph is better than none; this is the record of *why*, not just
*what*]

## Conditions (if "Approved with Conditions")

1. [Condition] — [what would need to be true to clear it]
2. [repeat as needed]

## Supporting Evidence

[Link to the certification report and any other evidence this decision
was actually based on]

## Approvers

Approved by: ______________________

Date: ______________________
```

## Notes on using this template

- This document should never be produced by the same process that
  produced the certification evidence, without a real decision point in
  between — even if it's the same person, the act of reading the
  evidence and deciding should be a distinct, deliberate step.
- "Conditions" is a real, load-bearing state (used in RC1 — GO WITH
  CONDITIONS was recorded, tracked, and cleared before Go-Live). Don't
  collapse it into a binary approved/rejected.
