# Gentleman-Programming/Gentleman.Dots

> Text-mode **installer** for a complete development environment (editor, shell, terminal).

## The problem
Setting up a coherent Neovim, shell, multiplexer and terminal takes hours.
The configuration gets lost from one machine to the next.

## What it actually does
A text interface has you choose Fish, Zsh or Nushell, Tmux, Zellij or Herdr, and a terminal emulator.
Installs a Neovim configuration with LSP, as well as the Claude Code and OpenCode CLIs.
Includes a Vim trainer in the form of a game.

## How it is wired
```mermaid
graph TD
  I["Installateur"] --> A["Terminaux : Ghostty, Kitty, WezTerm, Alacritty"]
  I --> F["GentlemanFish, Zsh, Nushell"]
  I --> T["GentlemanTmux, Zellij"]
  I --> NV["GentlemanNvim"]
  A --> F
  F --> T
  F --> S["starship.toml"]
```

## Trying it
```bash
brew install Gentleman-Programming/tap/gentleman-dots
gentleman-dots
```

## Cost and gotchas
Free. Replaces personal configuration files: check the backup it offers.
Windows requires WSL; Termux requires a local build.

## What it is not
The AI layer (memory, skills, agents) has been moved to the separate gentle-ai project.
These are one author's preferences, not a standard.

## Alternatives
- gentle-ai: an add-on for the AI layer, not a replacement.

## For you
Worth watching: handy for quickly equipping a WSL or Linux machine, but try it on a disposable machine because it imposes a single author's choices.
