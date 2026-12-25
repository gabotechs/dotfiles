---
name: retro
description: Conduct a post-session retrospective to identify friction and propose concrete improvements to the agent environment (linters, tests, hooks, repo AGENTS.md, skills).
disable-model-invocation: true
metadata:
  adapted-from: https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md
---

# Session Retrospective

Inspect the current session (or a specified past session) and the repo's
tooling/CI, then propose high-leverage improvements to the **environment** —
not one-off prompt tweaks.

## Audit categories

1. **Deterministic checks (highest priority)** — could a linter (`clippy`,
   `rustfmt`, etc.), type check, structural test, hook, or CI job have caught a
   mistake? Check existing repo configs first (an unwired or bypassed check is a
   finding). Mechanical violations belong in deterministic checks, never in
   `AGENTS.md` prose.
2. **Navigation & information access** — did the agent spend many turns hunting
   for files, hidden dependencies, logs, metrics, or runtime state that a short
   pointer, `verify` skill, or read-only CLI/log access would eliminate?
3. **Context & pruning** — put repo-specific conventions in the repo's
   `AGENTS.md` / `.agents/skills/` rather than global dotfiles. Flag global or
   repo rules that are no-ops, conflict, or belong in a linter instead.
4. **Tool economy** — flag slow or noisy tool calls (e.g., full workspace builds
   instead of crate-scoped checks, unfiltered output) that can be tightened.

## Output

- Rank findings by severity / ROI; skip empty categories and nitpicks.
- For each finding, state **what happened**, **the right layer**, and **the
  minimal change**.
- **Wait for confirmation** before editing any repo or dotfile configs.
