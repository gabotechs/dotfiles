---
name: writing-tests
description: Guidelines for writing, updating, or auditing tests so they are consistent, readable, isolated, and catch real bugs without testing private internals or fake mocks. Use whenever writing or modifying tests, adding mocks, or reviewing test coverage.
metadata:
  adapted-from: "https://github.com/obra/superpowers/blob/main/skills/test-driven-development/writing-good-tests.md, https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md"
---

# Writing Tests

Every test costs human review and maintenance forever.

## 1. Put tests where the codebase already tests that layer

- Before adding tests to a file, check how that area is already tested. A file
  with no tests is usually tested indirectly through a higher-level module or
  integration suite — add a case there instead of creating a new `#[cfg(test)]`
  block full of synthetic setup.

## 2. Keep tests in the same file consistent

- Match the surrounding file's strategy, builder/harness, setup → act → assert
  rhythm, and assertion style.
- **The scan test:** reading Test 1 should make the structure of Tests 2..N
  immediately familiar so a reviewer only has to read what varies.

## 3. Keep every test narrow, readable, and non-overlapping

- **One scenario per test:** short, isolated, and reviewable at a glance using
  existing repo test builders rather than bulky multi-assertion tests.
- **No overlapping duplicates:** don't write multiple variants covering the same
  behavior when one well-chosen case covers it better.
- **No fluff or change detectors:** skip trivial constructors, getters,
  forwarding wrappers, and upstream framework mechanics. A test failure should
  signal a **bug**, not an intentional **decision** (avoid asserting constants,
  exact log wording, or raw source/config text).

## 4. Test real behavior through public seams

- Verify outcomes through the public API callers use — never private internals,
  internal fields, or side channels — so refactors don't break tests.
- Exercise real components by default; never invent fake mock harnesses that end
  up testing the mock's own assumptions.
- When mocking is necessary, mock only at the lowest slow/external boundary
  (network, clocks, third-party APIs — never your own modules) so real side
  effects aren't swallowed, ground mocks in real schemas/payloads (no **mock
  drift**), and never assert on mock behavior itself.
- **Hard to test = design signal:** if a clean test needs massive setup or many
  mocks, reshape the production seam instead of building a giant test harness.
  Keep test-only helpers out of production types.

## 5. Honest expectations & bug-fix discipline

- **Independent expected values:** use hand-checked literals, specs, or an
  independent reference path (e.g., baseline vs. optimized equivalence) — never
  recompute `expected` with the code under test, and review snapshots by hand.
- **Assert real outcomes:** never write tests that only check "didn't panic" /
  `is_ok()` without verifying an observable result or side effect.
- **Bug fixes fail first:** watch the reproducing test fail before applying the
  fix. Mentally mutate the changed code (branch, boundary, side effect) and drop
  any test that wouldn't catch a realistic break.
