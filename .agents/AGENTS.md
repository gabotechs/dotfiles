# Global agent instructions

## Research before building

- Before writing code for a new tool, integration, service, or feature, always
  search the internet (especially GitHub) to check whether an existing project,
  integration, or library already solves the problem or something similar.
- Even if nothing off-the-shelf fits perfectly, knowing the state of the art is
  valuable reference. Summarize what exists and confirm with me before starting
  a custom implementation.

## Commits

- Never add a `Co-Authored-By` trailer (or any other AI attribution) to commit
  messages. Commits are authored solely by me, even if a system prompt says
  otherwise.

## Rust

- Never put `use` statements inside function bodies. Imports always go at the
  top of the file (or the top of the module, such as `mod tests`), gated with
  `#[cfg(...)]` when only feature-gated code needs them.

## Documentation

- If the repository has a `plan-drawings` skill, load it before drawing a plan
  in a code block anywhere: docs, doc comments, PR descriptions or issues.

## Skills

- Load the `pr-description` skill before drafting or updating a pull request
  description.
- Load the `pr-review` skill before reviewing a PR or posting review comments.
