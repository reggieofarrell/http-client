---
name: casadega-plan-execution
description: >-
  Carry out a durable implementation plan and preserve the decisions and
  verification needed for its handoff.
---
# Execute an implementation plan

Read the plan and applicable repository rules. Confirm the baseline and recheck contracts affected
by any intervening changes. Preserve settled decisions and invariants. Record material deviations
and their evidence in the existing handoff or PR as they arise. Get approval when a change goes
beyond the authorized scope or requires a consequential decision the user has yet to make.

Use the shared test-falsification rule for new and strengthened tests. Run focused checks as each
part settles and use the shared quality-gates rule for complete verification. Reuse matching gate
evidence and identify checks that failed, were skipped, or remain pending.

Review the diff against the acceptance criteria. Use [notes-template.md](notes-template.md) if a
separate handoff is needed. Prepare evidence for independent review only when required by the
repository, requested by the user, or justified by the consequences of the change.
