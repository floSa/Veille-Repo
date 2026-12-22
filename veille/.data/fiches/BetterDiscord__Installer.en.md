# BetterDiscord/Installer

> Graphical **installer** that adds, repairs or removes BetterDiscord on a Discord client.

## The problem
Installing a Discord modification by hand is tedious.

## What it actually does
Wails application (Go and Svelte) that finds Discord installations, downloads BetterDiscord and injects its files. Windows, macOS and Linux.

## How it is wired
```mermaid
flowchart TD
  UI["routes Svelte"] --> WJ["wailsjs Controller.js"]
  WJ --> CT["api/controller.go"]
  CT --> DI["discord/install.go"]
  DI --> INJ["discord/injection.go"]
  CT --> BI["betterdiscord/install.go"]
  BI --> DL["betterdiscord/download.go"]
```

## Trying it
```bash
winget install BetterDiscord.Installer
brew install --cask betterdiscord/tap/betterdiscord-installer
```

## Cost and gotchas
Unsigned binaries, hence system warnings. On Linux, Snap installations are impossible.

## What it is not
Not a Discord product: it modifies the client's files, which may break at each update.

## Alternatives
BetterDiscord CLI: for command-line use.

## For you
Skip it: customization of a messaging client, unrelated to data.
