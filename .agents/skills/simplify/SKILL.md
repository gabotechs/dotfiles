---
name: simplify
description: Post-edit cleanup pass that shrinks a diff to the minimum clear implementation before human review. Hunts for unnecessary code, unrequested assumptions, single-use abstractions, and missed repo helpers while preserving behavior.
argument-hint: "[path, branch, or PR]"
disable-model-invocation: true
metadata:
  adapted-from: "https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md, https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md, https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md, https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier"
---

# Simplify

Run a ruthless cleanup pass over recently changed code **after it works and
before a human reviews it**. The goal is the smallest, clearest diff that fully
solves the requested task — never cutting correctness, trust-boundary
validation, data-loss error handling, or tests for non-trivial logic.

## Workflow

### 1. Gather the diff

- If the user passed a target (path, commit range, branch, or PR), inspect that
  diff.
- Otherwise, inspect uncommitted changes plus branch commits ahead of the
  default/upstream branch (`git diff` against the merge-base).

### 2. Audit in parallel from fresh context

Dispatch parallel read-only subagents over the diff (one per axis) so each
audits without implementation bias:

1. **Scope & assumptions** — What in this diff was *not* actually requested?
   Look for speculative options, config knobs, fallback paths for impossible
   states, defensive over-handling of internal invariants, or unrelated cosmetic
   churn. Do **not** penalize purposeful refactors that reshape existing code so
   the new change fits naturally without workarounds.
2. **Reuse & reinvented wheels** — Did the diff hand-roll something that already
   exists? Check in order:
   - **This repo:** neighboring and shared modules for existing helpers, types,
     constants, or patterns.
   - **Stdlib & already-installed dependencies:** check the project's dependency
     manifest (`Cargo.toml`, `go.mod`, `package.json`, etc.) and inspect the
     actual APIs/docs of libraries already in use — agents frequently hand-roll
     utilities that an installed library already provides.
   - **External ecosystem:** if the diff introduces a non-trivial bespoke
     implementation (e.g., retry logic, parser, codec, scheduler, pool, CLI
     plumbing), search the web / GitHub / package registries to see what mature,
     well-supported tools or libraries already solve it — either to delete the
     custom code by adopting it, or to learn a cleaner design from how the
     ecosystem handles edge cases.
3. **Abstraction & deletion test** — Flag single-use wrappers, pass-through
   helpers, traits/interfaces with only one real implementation, redundant
   intermediate structs or type conversions, derivable state, and dead code left
   behind from earlier iterations. If deleting a layer makes complexity vanish
   instead of duplicating it across real callers, inline it.
4. **Altitude & stale assumptions** — Is the change bolted on as a workaround
   over assumptions in the existing code that no longer hold (patching a symptom
   in callers or layering special cases)? Flag places where reshaping the
   underlying code first would eliminate the workaround and reduce total
   complexity.

### 3. Apply safe cuts & re-verify

- Merge overlapping findings and apply every cleanup that **preserves intended
  behavior** and reduces total complexity.
- For **unrequested assumptions** that would change behavior if removed,
  **adding a new external dependency**, or **larger refactors** to reshape stale
  assumptions in existing code, do **not** do them silently — list them
  explicitly for the user to approve (including roughly how much code could be
  deleted and how well-supported any suggested library is).
- Re-run the relevant tests/checks after applying edits so the simplified diff
  is proven green.

### 4. Report concisely

Summarize in a few bullets:
- **Cut / simplified:** what was removed or inlined (with rough LOC delta).
- **Flagged for your call:** any speculative features/assumptions to drop, or
  deeper refactors that would replace a workaround with a cleaner design.
- **Verification:** exact check/test command re-run and its result.
