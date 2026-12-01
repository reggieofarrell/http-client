# Complete and source-verified work

- Before changing a contract, identify what could depend on it. Trace the relevant producers,
  consumers, alternate entry points, tests, docs, generated output, configuration, workflows, and
  infrastructure. Expand the search as evidence warrants. A category with no plausible dependency
  needs no separate search or written disposition.
- Verify claims against current source, configuration, command output, or an authoritative external
  source. Tickets, comments, earlier turns, and summaries are leads for investigation.
- For reviews and migrations, challenge the claims that matter to correctness. Use a focused
  executable probe where it can resolve uncertainty and can run safely.
- Before handoff, review the diff for missed dependencies and applicable failure modes, including
  boundary inputs, concurrency, cleanup, and generated output. Resolve in-scope gaps and report any
  verification limits. Apply the shared quality-gates rule to decide when complete checks are
  required.
