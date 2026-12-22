# BruceLanLan/bruceblue-ghostty-config

> **Configuration file** for the Ghostty terminal, designed for working with Claude Code.

## The problem
Setting up splits, zoom and theme in a terminal takes time.

## What it actually does
Provides a `config`: Cmd+D to split the screen, Cmd+Shift+Enter to enlarge, a Catppuccin Mocha theme with blur and preserved layout.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> CF["config"]
  RD["README.md"] --> CF
  CF --> GH["~/.config/ghostty/config"]
  GH --> TH["thème et raccourcis"]
```

## Trying it
```bash
brew install --cask claude-code starship fastfetch btop
```
Then copy `config` to `~/.config/ghostty/config` and reload with Cmd+Shift+comma.

## Cost and gotchas
Free. The listed shortcuts assume macOS; back up your configuration before overwriting it.

## What it is not
Not a plugin or an integration with Claude Code.
No declared license.

## Alternatives
- None cited in the README.

## For you
Skip: a few shortcuts to copy over if you use Ghostty, no value beyond that.
