# josean-dev/dev-environment-files

> Personal shell, terminal and Neovim configuration files, for inspiration.

## The problem
Setting up a comfortable terminal environment from scratch takes time.

## What it actually does
Folders linkable to the home directory with GNU stow: zsh, WezTerm, tmux, Neovim, window managers and bars.
Neovim loads its plugins from `init.lua` via lazy.nvim.
The README points to detailed videos and articles.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> Z["zsh/.zshrc"]
  W["wezterm/.wezterm.lua"] --> Z
  T["tmux/.tmux.conf"] --> Z
  R --> I["nvim init.lua"]
  I --> L["lazy.lua"]
  L --> P["josean/plugins"]
  I --> C["josean/core"]
```

## Trying it
```bash
stow nvim
```
After cloning the repository into your home folder and installing GNU stow.

## Cost and gotchas
Free, mainly designed for macOS. Nerd Font, Ripgrep and Neovim 0.9 or later required; no declared license.

## What it is not
Not a ready-to-use distribution: the author advises against applying them blindly.
Not maintained like a product, old configs will be removed.

## Alternatives
No alternative named in the README.

## For you
Skip: personal editor settings, to pick from if need be, nothing at stake professionally.
