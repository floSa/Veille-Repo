# tw93/Kaku

> Preconfigured **macOS terminal**, derived from WezTerm, designed for coding with agents.

## The problem
Setting up a terminal's fonts, themes, shell and shortcuts takes time, and you lose sight of your running agents.

## What it actually does
Tabs and panes restored on reopening, indication of the active agent and Claude Code notifications, an optional AI assistant with your own service, remote access through a browser, built-in shell tools and Lua configuration.

## How it is wired
```mermaid
flowchart TD
  CLI["kaku/src CLI et IA"] --> CFG["config/src"]
  GUI["kaku-gui/src"] --> MUX["mux/src"]
  GUI --> FONT["wezterm-font"]
  MUX --> TERM["term/src"]
  TERM --> TW["termwiz/src"]
  REM["kaku-remote"] --> MUX
```

## Trying it
```bash
brew install --cask kaku
kaku init
kaku --version
```

## Cost and gotchas
Free. The assistant uses your own key or service, at your expense. `kaku remote` opens access to your machine: protect the link.

## What it is not
It is available on neither Linux nor Windows. It provides no AI model.

## Alternatives
The README cites iTerm2, Warp, Ghostty and WezTerm without giving a repository.

## For you
Worth trying if you work on a Mac with several agents in parallel; irrelevant on your Linux setup under WSL.
