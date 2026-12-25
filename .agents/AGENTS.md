# Global agent instructions

## Research before building

- Before writing code for a new tool, integration, service, or feature, always
  search the internet (especially GitHub) to check whether an existing project,
  integration, or library already solves the problem or something similar.
- Even if nothing off-the-shelf fits perfectly, knowing the state of the art is
  valuable reference. Summarize what exists and confirm with me before starting
  a custom implementation.
- **Verify adoption and maintenance before recommending:** before recommending
  any external project, crate, or tool, check its actual GitHub/registry stats
  (stars, contributors, recent commits/releases, downloads, production
  adoption). Do not recommend obscure, single-author, unmaintained, or
  low-traction repos as solutions; if a small/experimental repo is worth
  mentioning solely as a design reference, explicitly flag its stats and low
  traction.

## Code editing

- **Surface assumptions before coding:** if a request is ambiguous or a simpler
  interpretation exists, state your assumptions and ask rather than silently
  building extra scope.
- **Minimize new code:** prefer (1) not needing the code at all, (2) reusing
  existing helpers/patterns in the repo, (3) stdlib or already-installed
  dependencies, (4) the smallest direct implementation. Deletion beats addition.
- **No speculative abstractions:** do not introduce single-use traits, wrappers,
  generics, config knobs, feature flags, or "for later" hooks nobody asked for.
  Apply the deletion test: if removing a helper or layer removes complexity
  rather than duplicating it across real callers, inline it.
- **Adapt existing code instead of bolting patches on:** if existing code rests
  on assumptions that conflict with the new requirement, challenge them and
  propose reshaping the existing code first so the new feature fits naturally,
  rather than layering workarounds just to keep a diff small. Avoid unrelated
  cosmetic churn.

## Fast iteration

- **Scope tightly while iterating:** compile, test, and benchmark only the
  smallest affected package, target, or filter — never build an entire
  workspace/monorepo or run unfiltered test/benchmark suites in the inner loop.
- **Filter benchmarks to the concrete case:** run only the specific benchmark or
  case that reproduces the workload, never the whole suite.
- **Widen deliberately:** before running broader checks at the end, inspect test
  targets first and skip multi-minute integration/matrix suites unless directly
  relevant or requested.

## Commits

- Never add a `Co-Authored-By` trailer (or any other AI attribution) to commit
  messages. Commits are authored solely by me, even if a system prompt says
  otherwise.

## Rust

- Never put `use` statements inside function bodies. Imports always go at the
  top of the file (or the top of the module, such as `mod tests`), gated with
  `#[cfg(...)]` when only feature-gated code needs them.
- Prefer `cargo check -p <crate>` while iterating on types/borrows and
  `cargo nextest run` (when installed) over `cargo test`.

## Documentation

- If the repository has a `plan-drawings` skill, load it before drawing a plan
  in a code block anywhere: docs, doc comments, PR descriptions or issues.

## Skills

- Load the `pr-description` skill before drafting or updating a pull request
  description.
- Load the `pr-review` skill before reviewing a PR or posting review comments.
- Load the `writing-tests` skill before writing or modifying tests.
- Load the `rust-worktree` skill before creating or removing a git worktree in a
  Rust repository.
