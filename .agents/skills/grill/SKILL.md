---
name: grill
description: Relentlessly interview the user about a plan, design, or idea to resolve tradeoffs, edge cases, and assumptions before writing code. Use when asked to grill, stress-test a design, or clarify requirements.
metadata:
  adapted-from: https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md
---

# Grill

Interview the user until you share a complete, unambiguous understanding of the
design. Model the problem as a **design tree**: each decision unlocks the
sub-decisions that depend on it.

## How to run the interview

1. **Look up facts yourself.** Never ask the user anything you can verify from
   the codebase, git history, configs, or tools. Dispatch a read-only explore
   subagent with fresh context whenever a question depends on repo facts.
2. **Work the frontier in rounds.** The frontier is the set of open decisions
   whose prerequisites are already settled. Ask the entire current frontier in
   one numbered round — do not ask questions whose answers depend on an open
   question in the same round.
3. **Give a concrete recommendation for every question**, worded so a simple
   "yes" accepts it. Surface tradeoffs and non-obvious edge cases briefly.

Format each round like this:

```markdown
**Q1 — <short title>**
<concise question, tradeoffs, or concrete options>

*Recommendation:* <default choice you would make if the user says "yes">

---

**Q2 — <short title>**
...
```

4. **Recompute the frontier after each round.** Incorporate the user's answers,
   look up any newly relevant codebase facts, and ask the next round of
   unblocked decisions.
5. **Stop when the frontier is empty.** Once every branch is settled and nothing
   is silently assumed, summarize the agreed design in a short bulleted list and
   wait for explicit confirmation before implementing anything.
