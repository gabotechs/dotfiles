---
name: handoff
description: Compact the current session into a crisp handoff document in a temp directory so a fresh session or different coding agent can continue seamlessly.
argument-hint: "[focus for next session]"
disable-model-invocation: true
metadata:
  adapted-from: https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md
---

# Session Handoff

Write a concise handoff document summarizing the current session so a fresh
agent (in Claude Code, Codex, or OpenCode) can pick up without re-deriving
context.

## Where to save it

- Write the file inside the OS temporary directory (`$TMPDIR`, falling back to
  `/tmp`) — **never** inside the git workspace.
- Name it clearly, e.g. `handoff-<repo-or-topic>-<YYYYMMDD-HHMM>.md`, and print
  the full path at the end of your reply.

## What to include

Start with the exact timestamp (`YYYY-MM-DD HH:MM TZ`) and a one-line warning
that every factual claim was true at that time and may have drifted — the next
agent must verify live state (`git status`, branch, PRs, CI) before acting.

Then cover only what the next agent needs:

1. **Goal & focus** — what we are trying to accomplish (if the user passed
   arguments or a focus note, tailor the entire handoff around it).
2. **Decisions & dead ends** — key design choices already settled and approaches
   we ruled out (with brief reasons so the next agent does not retry them).
3. **Current state & references** — point to files, commits, branches, PRs,
   issues, or plan docs by path/URL. **Do not** copy-paste diffs, specs, or
   code already stored on disk or in git.
4. **Verification commands** — the exact commands to build, test, or smoke-check
   the current change.
5. **Next steps** — concrete, ordered actions to take next, plus open unknowns.
6. **Suggested skills** — list any skills the next agent should load.

## Redaction

- Strip all secrets, tokens, API keys, credentials, and unnecessary PII before
  writing the file.
