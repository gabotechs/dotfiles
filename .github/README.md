# Dotfiles

Personal dotfiles managed as a bare Git repository (`$HOME/.cfg`) with `$HOME`
as the work tree.

> **For AI coding agents:** You can follow this document to install and verify
> these dotfiles on a fresh machine. Inspect what is already installed first,
> back up any conflicting files instead of overwriting them, and ask the user
> which optional tools/apps they want on this machine before installing them.

## 1. Bootstrap the bare repository

```sh
git init --bare "$HOME/.cfg"
alias config='git --git-dir="$HOME/.cfg/" --work-tree="$HOME"'
config config --local status.showUntrackedFiles no
config remote add origin git@github.com:gabotechs/dotfiles.git
```

*(If SSH keys are not set up on this machine yet, use
`https://github.com/gabotechs/dotfiles.git` instead and switch to SSH later.)*

Before pulling, check if any tracked files already exist in `$HOME` (such as
`~/.zshrc`, `~/.claude/CLAUDE.md`, or `~/.codex/AGENTS.md`). Back them up to
`~/.cfg-backup/` rather than forcing an overwrite, then pull and initialize
submodules:

```sh
config pull origin main
config submodule update --init --recursive
```

Submodules:
- `.config/nvim` → [`gabotechs/kickstart.nvim`](https://github.com/gabotechs/kickstart.nvim)

## 2. Shell & CLI dependencies expected by `.zshrc`

Install the core dependencies required for `.zshrc` to load cleanly:

| Tool | Required? | Why `.zshrc` expects it |
| :--- | :--- | :--- |
| **Homebrew** (macOS) | Core | `/opt/homebrew/bin` and `GOROOT=/opt/homebrew/opt/go/libexec` are added to `PATH` |
| **`zoxide`** | Core | Called unconditionally via `eval "$(zoxide init zsh)"` |
| **`fzf`** | Core | Sourced from `~/.fzf.zsh` inside `zvm_after_init` so `Ctrl-R` works with `zsh-vi-mode` (run `$(brew --prefix)/opt/fzf/install` to generate `~/.fzf.zsh`) |
| **`neovim`** (`nvim`) | Core | `EDITOR`/`VISUAL`, `vim` alias, and `.config/nvim` |
| **`lazygit`** | Core | `lg` and `lconfig` aliases |
| **Oh My Zsh** | Auto-installed | `.zshrc` installs `~/.oh-my-zsh` automatically if missing (`git`, `aws` plugins) |
| **`zsh-vi-mode`** | Auto-installed | `.zshrc` clones it into `$ZSH/custom/plugins/zsh-vi-mode` automatically |
| **`xclip`** (Linux only) | Core on Linux | Used by `cbread`/`cbprint` for `zsh-vi-mode` clipboard integration (macOS uses built-in `pbcopy`/`pbpaste`) |
| **`exa`** (or `eza`) | Optional | `.zshrc` aliases `ls=exa` when `exa` is installed |

### Machine-local shell overrides
Put machine-specific or work-specific exports, tokens, and aliases in
**`~/.zshrc-custom`** (sourced automatically by `.zshrc` if present, and never
tracked in this repo).

## 3. Optional apps, fonts & toolchains

Confirm with the user which of these to install on the current machine:

- **Terminal & font:** `alacritty` (`.alacritty.toml`) + **`JetBrainsMono Nerd Font`** (`brew install --cask font-jetbrains-mono-nerd-font`)
- **macOS keyboard:** `karabiner-elements` (`.karabiner/hyper-key.json`)
- **Editors:** VS Code (`.vscode/`), JetBrains IdeaVim (`.ideavimrc`)
- **Toolchains referenced in `PATH`:** `go`, `pnpm`, `rustup`/`cargo` (plus optional `cargo-nextest` and `sccache`), `flutter`

## 4. Coding agents setup (Claude Code, Codex, OpenCode, Pi)

All global agent instructions and portable skills live under `~/.agents/` and
are wired into each harness via relative symlinks:

- `~/.agents/AGENTS.md`
  - `~/.claude/CLAUDE.md` → `../.agents/AGENTS.md`
  - `~/.codex/AGENTS.md` → `../.agents/AGENTS.md`
  - `~/.config/opencode/AGENTS.md` → `../../.agents/AGENTS.md`
  - `~/.pi/agent/AGENTS.md` → `../../.agents/AGENTS.md`
- `~/.agents/skills/*`
  - Discovered natively by **Codex**, **OpenCode**, and **Pi**
  - Symlinked per-skill into `~/.claude/skills/<name>` → `../../.agents/skills/<name>` for **Claude Code**

### Verify after install
1. Confirm every symlink under `~/.claude/`, `~/.codex/`, `~/.config/opencode/`, and `~/.pi/agent/` resolves to an existing file or directory.
2. Start a fresh `zsh` login shell (`zsh -l -c 'echo ok'`) and verify `.zshrc` loads without missing-command errors (`zoxide`, `fzf`, `nvim`, `config status`).

## Repository hygiene

This repository is **public**. Never `config add` secrets, credentials,
machine-specific configs (`~/.config/opencode/opencode.jsonc`,
`~/.claude/settings.json`, `~/.codex/config.toml`, `~/.pi/agent/mcp.json`), or
work-specific skills.
