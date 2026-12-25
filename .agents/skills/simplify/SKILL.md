---
name: simplify
description: Post-edit cleanup pass that shrinks a diff to the minimum clear implementation before human review. Hunts for unnecessary code, unrequested assumptions, single-use abstractions, and reinvented wheels while preserving behavior.
argument-hint: "[path, branch, or PR]"
disable-model-invocation: true
metadata:
  adapted-from: "https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md, https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md, https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md, https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier"
---

# Simplify

Run a cleanup pass over recently changed code **after it works and before a
human reviews it**, shrinking the diff to the clearest minimal implementation
without breaking correctness or behavior.

## Workflow

### 1. Gather the diff

- If given a target (path, commit range, branch, or PR), inspect that diff.
- Otherwise, inspect uncommitted changes plus branch commits ahead of the
  merge-base with the upstream/default branch.

### 2. Audit from fresh context (single subagent)

Dispatch **one** fresh read-only subagent over the diff (explicitly instructed
not to spawn further subagents) to audit four areas:

1. **Scope & assumptions** — unrequested options, config knobs, impossible-state
   fallbacks, or unrelated cosmetic churn. Do **not** penalize purposeful
   refactors that adapt existing code so the change fits cleanly.
2. **Reuse & reinvented wheels** — check in order:
   - **This repo:** neighboring/shared helpers, types, or patterns.
   - **Stdlib & installed dependencies:** read the dependency manifest
     (`Cargo.toml`, `go.mod`, `package.json`, etc.) and check real library APIs
     before keeping hand-rolled utilities.
   - **External ecosystem:** for non-trivial bespoke mechanisms (parser, retry,
     codec, pool, scheduler, etc.), search GitHub/registries for mature,
     well-supported tools that could delete the custom code or reveal a cleaner
     design.
3. **Abstraction & tests** — single-use wrappers, traits with one real
   implementation, redundant intermediate structs, derivable state, dead code
   (apply the Deletion Test), plus bloated, overlapping, or change-detector
   tests (per `writing-tests`).
4. **Altitude & stale assumptions** — workarounds bolted over outdated
   assumptions in existing code where reshaping the underlying code first would
   lower total complexity.

### 3. Apply safe cuts & re-verify

- Apply cleanups that preserve intended behavior and reduce total complexity.
- Do **not** silently drop questionable scope that changes behavior, add a new
  external dependency, or start a large refactor — list those for approval
  (including rough LOC savings and library health/support where relevant).
- Re-run relevant checks/tests so the simplified diff is proven green.

### 4. Report concisely

- **Cut / simplified:** what was removed or inlined (with rough LOC delta).
- **Flagged for your call:** speculative scope, external-library candidates, or
  deeper refactors left for your decision.
- **Verification:** exact check/test command re-run and result.
