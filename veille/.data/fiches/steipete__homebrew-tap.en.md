# steipete/homebrew-tap

> **Homebrew tap** distributing Peter Steinberger's command line tools and macOS applications.

## The problem
Installing and updating these tools by hand, one by one, is tedious.

## What it actually does
Provides formulae (for example `mcporter`, `oracle`, `peekaboo`) and casks.
A workflow updates the formulae, verifying the SHA-256 sums when the assets are provided.
A script generates JSON metadata in `api/cask`.

## How it is wired
```mermaid
flowchart TD
  RM["README.md"] --> FO["Formula/oracle.rb"]
  RM --> FM["Formula/mcporter.rb"]
  RM --> CC["Casks/codexbar.rb"]
  CC --> AJ["api/cask/codexbar.json"]
  TU["test_update_formula.py"] --> FO
  TM["tap_migrations.json"] --> FM
```

## Trying it
```bash
brew tap steipete/tap
brew trust --tap steipete/tap
brew install steipete/tap/<name>
```

## Cost and gotchas
Free. Some tools have their own permissions or keys (see `brew info`). The `trust` command grants trust to a third-party tap.

## What it is not
It is not the code of the tools.
Some OpenClaw formulae have moved to `openclaw/tap`.

## Alternatives
- openclaw/tap: hosts the migrated formulae.

## For you
Watch it if on Mac: `mcporter` and `oracle` are of interest for work with agents, to be installed individually.
