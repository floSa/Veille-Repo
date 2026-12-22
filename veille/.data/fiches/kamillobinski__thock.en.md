# kamillobinski/thock

> **macOS utility** that plays mechanical keyboard sounds on every keystroke.

## The problem
A silent keyboard does not give the audible feedback of mechanical switches.

## What it actually does
Audio engine in Swift on AudioQueue, to limit latency.
Sound packs described in JSON, added by dropping in a folder.
Mutes the sound while Apple Music, Spotify or VLC are playing; controlled by CLI and a Raycast extension.

## How it is wired
```mermaid
flowchart TD
  AD["AppDelegate.swift"] --> VW["Views/"]
  VW --> MG["Managers/"]
  MG --> SV["Services/"]
  MG --> HP["Helpers/"]
  HP --> MD["Models/ Soundpack"]
  CLI["cli/thock-cli"] --> MG
```

## Trying it
```sh
brew install --cask kamillobinski/thock/thock
```

## Cost and gotchas
Free, macOS 13.5 or later. An application that listens to the keyboard asks for sensitive permissions.

## What it is not
Not a key remapper, and nothing for Linux or Windows.

## Alternatives
Not documented in the README (paid alternatives are mentioned without being named).

## For you
Skip: a macOS desktop comfort, unrelated to data, models or deployment.
