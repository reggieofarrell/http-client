# Repository quality gates

- Use concise Conventional Commit messages when the repository requests a commit. Respect the
  configured commitlint policy and protected-branch workflow.
- Treat Husky hooks, lint-staged checks, CI jobs, and the repository's canonical complete-check
  command as contracts. Do not bypass, weaken, or downgrade them merely to make a change pass.
- Diagnose the underlying defect when a gate fails. A human may authorize an emergency bypass, but
  an agent must not make that policy decision implicitly.
- Coverage thresholds are ratchets. Add meaningful tests or document an explicitly reviewed
  recalibration; never lower a threshold as a convenience.
- Secret and security scans fail closed. A finding, malformed result, or scanner failure blocks.
  Only an explicitly modeled unavailable-prerequisite status may use a documented soft-skip path.
- Hooks may skip redundant non-security work only through a tested, fail-closed proof that the
  outgoing change was already verified. Ambiguous history, new commits, hand-resolved conflicts, and
  malformed input run the normal gates.
- When configuring a shared tooling command, read the installed package's
  `docs/configured-workflows.md` and README for the pinned version. Follow the indexed
  `casadega-repo-tooling-config` rule when the project selects it.
- Directly invoked hook files must retain executable mode. Keep the repository's hook-permission
  canary and its tests when changing agent or Git-hook configuration.
- In Husky-managed repositories, use the configured hook-activation check before the first commit or
  push from a worktree. Repair a missing installation through the repository's setup command before
  relying on the local gates.
- During implementation and for a local handoff, run checks that exercise the changed behavior or
  artifact. Reserve the repository's complete gate for an explicitly requested check or a boundary
  where the repository requires it, such as merge readiness, push, or release.
- Use an existing hook or CI result for that boundary when it covers the same revision or verified
  tree, the current command, and the relevant environment and inputs. Check that every required step
  completed successfully. Rerun affected checks when that evidence is missing or no longer applies.
  Identify pending, skipped, and unavailable checks separately.
