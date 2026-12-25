---
name: rust-worktree
description: Create, seed, and clean up git worktrees in Rust repositories without cold-compiling from scratch or hitting Cargo lock contention. Use whenever creating or removing a git worktree in a Rust workspace.
---

# Rust Worktrees

Avoid paying a cold Rust rebuild on every new git worktree, while preventing
Cargo lock contention and runaway disk usage.

## 1. Create the worktree

```sh
git worktree add <worktree-path> -b <branch> <base>
```

## 2. Seed `target/` with Copy-on-Write (only if this worktree will build)

Skip seeding for read-only research or review worktrees that will not run
`cargo`.

When the worktree will compile Rust and the primary checkout has a warm
`target/` directory (find the primary checkout via `git worktree list`):

- **macOS (APFS):**
  ```sh
  cp -cR <primary-checkout>/target <worktree-path>/target
  ```
- **Linux (Btrfs / XFS):**
  ```sh
  cp -a --reflink=always <primary-checkout>/target <worktree-path>/target
  ```
  Use `--reflink=always` so non-CoW filesystems fail fast instead of doing a slow
  full byte copy; if it fails, skip seeding and build normally.

### Hard rules

- **Never** symlink `target/`, hard-link (`cp -l`), or share one
  `CARGO_TARGET_DIR` across parallel worktrees — Cargo takes an exclusive
  `.cargo-lock`, feature unification thrashes across branches, and stale
  binaries can leak between worktrees.
- **Never** export a custom per-worktree `CARGO_TARGET_DIR` if `sccache` or
  another `RUSTC_WRAPPER` is active (different target-dir env vars bust the
  cache key).
- Do not run `cargo clean` unless diagnosing corrupted build artifacts.

## 3. Iterate narrowly inside the worktree

- Scope checks, tests, and benchmarks to the smallest affected target:
  - Type/borrow iteration: `cargo check -p <crate>`
  - Tests: `cargo nextest run -p <crate> <test_filter>` (or `cargo test -p <crate> --test <file> <filter>`)
  - Benchmarks: `cargo bench --bench <name> -- <single_case>`
- Avoid full-workspace builds, unfiltered `cargo bench`, or known multi-minute
  integration suites during inner-loop iteration.

## 4. Clean up when done

Remove finished worktrees (`git worktree remove <worktree-path>`) promptly.
APFS/CoW clones start free, but as the primary checkout rebuilds, each stale
worktree pins old artifact generations on disk.
