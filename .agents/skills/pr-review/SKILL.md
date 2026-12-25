---
name: pr-review
description: Review a pull request, diff, or branch changes and draft or post GitHub review comments. Use whenever asked to review code, audit a PR, or leave review comments.
---

# Code review

## How to review

- **Read-only:** do not edit repository files during a review.
- Review from fresh context whenever possible (if you wrote the changes in this
  session, delegate the diff review to a subagent so it inspects the code
  without implementation bias).
- Read the diff against the surrounding codebase, the repository's `AGENTS.md`
  / `CLAUDE.md`, and the PR's stated intent.

## What to check

1. **Correctness & blast radius** — hidden bugs, edge cases, invariants,
   trust-boundary validation, data-loss error handling, and **callers outside
   the diff** whose assumptions might break.
2. **Simplicity & design** (per global `AGENTS.md` and the `simplify` skill) —
   unnecessary new code, speculative or single-use abstractions (Deletion Test),
   reinvented wheels already solved by this repo or installed/ecosystem
   libraries, and workarounds bolted over stale assumptions where reshaping
   existing code first would yield a cleaner design.
3. **Tests** — load the `writing-tests` skill whenever the PR touches tests (or
   is missing tests for risky logic). Flag: tests added to internal files that
   are better tested at a higher layer, inconsistent test shapes within the same
   file, bulky or overlapping tests, private-internal / mock-testing patterns,
   change detectors, and tautological assertions.
4. **Conventions** — violations of repo-specific or global rules (e.g., Rust
   `use` statements inside function bodies). Skip cosmetic nitpicks.

## Comment structure

Structure every review comment like this:

```
<short to the point summary>

<if necessary, longer explanation, but only if the short explanation falls short>

<if there's a hidden bug, enumerated list of steps to reproduce, each list point should be small and concise>
```

- Only add the explanation and reproduction steps when they are needed. Most
  comments are just the summary.

## Output & GitHub posting

- **Local diffs** (uncommitted or unpushed branch): print findings in the
  terminal.
- **GitHub PRs:** always post review comments as a **pending review** (leave out
  `event` when creating it through the API) so I can check them and submit the
  review myself. Never submit a review directly.
