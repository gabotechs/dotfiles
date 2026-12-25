---
name: retro
description: Conduct a post-session retrospective to identify friction and propose concrete improvements to the agent environment (linters, tests, hooks, repo AGENTS.md, skills).
disable-model-invocation: true
metadata:
  adapted-from: https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md
---

# Session Retrospective

Analyze what slowed the agent down or caused mistakes in the current session
(or a specific past session if the user points to one), and propose high-leverage
improvements to the **environment** — not just one-off prompt tweaks.

## Audit categories

Inspect the session and the repo's existing tooling/CI first, then look for
concrete findings across:

1. **Deterministic checks (highest priority)**
   - Could a linter (e.g. `clippy`, `rustfmt`, `eslint`), type check, structural
     test, hook, or CI job have caught a mistake the agent made?
   - Check the repo's existing lint/test/CI config first — an existing check that
     isn't wired up or is silently bypassed is a finding.
   - **Rule:** mechanical violations (banned APIs, import shapes, formatting,
     invariants) always belong in a deterministic check with an actionable error
     message, **not** as prose in `AGENTS.md`.
2. **Navigation & information access**
   - Did the agent spend many turns hunting for files, hidden dependencies,
     logs, metrics, or runtime behavior?
   - Could a short navigation pointer, a `verify` skill, or read-only access to
     logs/CLI tools remove that blind spot?
3. **Repo-local context & skills**
   - Put repo-specific conventions, build/test loops, and recurring workflows in
     the repository's `AGENTS.md` / `.agents/skills/` rather than global
     dotfiles.
   - Keep `AGENTS.md` lean (mostly pointers and critical invariants); put
     multi-step procedures in on-demand skills.
4. **Global dotfiles & no-op pruning**
   - Flag any global instructions (`~/.agents/AGENTS.md`) or skills that didn't
     affect behavior, conflicted with each other, or belong at the repo/linter
     layer instead.
5. **Tool economy**
   - Flag unusually slow or token-heavy tool calls (e.g. full workspace builds
     instead of crate-scoped checks, unfiltered command output) that can be
     tightened.

## Output

- Present findings **ranked by severity / ROI** — skip empty categories and
  avoid nitpicks.
- For each finding, state: **what happened**, **the right layer to fix it**,
  and **the exact minimal change** proposed.
- **Wait for user confirmation** before editing any repo or dotfile configs.
