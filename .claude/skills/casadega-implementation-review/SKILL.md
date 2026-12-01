---
name: casadega-implementation-review
description: >-
  Independently verify a plan-backed implementation against its acceptance
  criteria and report actionable findings.
---
# Review a plan-backed implementation

Compare the plan and diff. Verify the acceptance claims that matter against source or directly
observable results. Treat the implementer's narrative as a lead. Evaluate deviations on their merits
and check for plausible missed consumers and failure modes.

Reuse trustworthy gate results under the shared quality-gates rule. Check the tested revision or
tree, command, applicable environment, and completed result. Rerun the affected checks when the
evidence is missing, no longer applies, or gives a concrete reason for doubt. Run a complete gate
when the applicable boundary requires it and matching evidence is unavailable.

Use independent focused probes where they can expose a meaningful defect. Repeat an existing
negative control if its evidence is weak or a consequential behavior still needs independent proof.
A test added or materially strengthened during authorized follow-up work follows the shared
test-falsification rule.

Keep an independent review read-only apart from temporary, fully reverted probes. Report confirmed
findings first with severity, location, evidence, impact, and what would close them. Use
[review-template.md](review-template.md) where a durable report is useful.
