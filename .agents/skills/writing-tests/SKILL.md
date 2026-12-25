---
name: writing-tests
description: Guidelines for writing, updating, or auditing tests so they are consistent, readable, isolated, and catch real bugs without testing private internals or fake mocks. Use whenever writing or modifying tests, adding mocks, or reviewing test coverage.
metadata:
  adapted-from: "https://github.com/obra/superpowers/blob/main/skills/test-driven-development/writing-good-tests.md, https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md"
---

# Writing Tests

Every test costs human review and maintenance forever. Write tests that are
short, isolated, consistent with their neighbors, and verify real behavior
through public seams.

## 1. Put tests where the codebase already tests that layer

- **Before adding tests to a file, check how that area is already tested.**
  If a file has no tests, that is usually intentional — its behavior is tested
  indirectly through a higher-level module or an integration test suite.
- Prefer adding a case to the existing test suite or harness over creating a
  new `#[cfg(test)]` module full of synthetic setup in an internal file.

## 2. Keep a consistent shape across tests in the same file

- **Match the surrounding file's testing strategy and structure.** If a chain
  of tests covers different aspects of the same feature, every test should
  follow the exact same rhythm (same builder/harness, same setup → act → assert
  flow, same assertion style).
- **The scan test:** once a human has read Test 1, they should immediately
  recognize the structure of Tests 2..N and only have to read what varies.
- Avoid mixing vastly different test strategies, ad-hoc helpers, or assertion
  styles inside the same test file.

## 3. Keep every test narrow, readable, and non-overlapping

- **One scenario per test:** test one focused behavior or edge case per test
  function rather than bundling many unrelated checks into a single bulky test.
- **Short and reviewable:** a human should be able to verify what a test proves
  at a glance. Extract shared setup into the repo's existing test builders
  rather than copy-pasting walls of boilerplate.
- **No overlapping duplicates:** do not write multiple tests that cover the same
  behavior from slightly different angles when one well-chosen test clearly
  covers it better. Every test should earn its place by catching a distinct
  failure mode.
- **No fluff or change detectors:** skip tests for trivial constructors,
  getters, forwarding wrappers, or upstream framework mechanics. Ask whether a
  failure would mean a **bug** or an intentional **decision** — avoid asserting
  constants, exact log wording, or raw source/config text; test the behavior
  that depends on the decision instead.

## 4. Test real behavior through public seams (no fake mock theaters)

- **Avoid testing private internals or asserting through side channels.**
  Verify outcomes through the same public API callers use (not by peeking at
  internal fields or private endpoints) so internal refactors keep tests green.
- **Exercise real components by default.** Never invent elaborate mock
  harnesses or synthetic helpers that end up testing the mock's own assumptions
  rather than real behavior.
- **If mocking a boundary is necessary:** mock only at the lowest slow/external
  boundary (network, clocks, third-party APIs — never your own internal
  modules) so you don't silently swallow real side effects. Ground mock
  responses in real types, schemas, or recorded payloads to prevent **mock
  drift**, and never assert on mock behavior itself.
- **Hard to test = design signal:** if writing a clean test requires massive
  setup, reaching into internals, or mocking several collaborators, reshape the
  production seam/interface instead of building a giant test harness around it.
- Keep test-only helpers and cleanup out of production types and APIs.

## 5. Honest expectations & bug-fix discipline

- **Independent expected values:** use hand-checked literals, table-driven
  `want` cases, specs, or an independent reference path (e.g., comparing an
  optimized/adaptive execution against a baseline execution for exact result
  equivalence). Never recompute `expected` with the same logic under test, and
  review generated snapshots by hand before accepting them.
- **Assert real outcomes:** never write tests that only check "didn't panic" /
  `is_ok()` without verifying an observable result or side effect.
- **Bug fixes fail first:** write the reproducing test before applying the fix
  and confirm it fails for the expected reason.
- **Quick check before finishing:** mentally mutate the code you changed (flip
  a branch, boundary, or drop a side effect) — if a realistic bug wouldn't fail
  any test, add a targeted case; if a test wouldn't catch a realistic bug,
  delete it. Run the broader relevant suite and report any failures honestly.
