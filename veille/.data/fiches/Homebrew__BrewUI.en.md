# Homebrew/BrewUI

> **Homebrew's official macOS graphical interface, for those who avoid the terminal.**

## The problem
Discovering and updating packages on the command line puts some users off.
Third-party interfaces sometimes hide what is being run.

## What it actually does
A SwiftUI application to search, install and update packages.
It drives the `brew` command and the Homebrew JSON API.
Read-only diagnostics, configuration, command console and service status.

## How it is wired
```mermaid
flowchart TD
  ui["MainWindowView.swift"] --> repo["BrewRepositories"]
  repo --> cmd["BrewCommandService.swift"]
  cmd --> brew["brew CLI"]
  repo --> apic["BrewAPIClient.swift"]
  apic --> json["API JSON Homebrew"]
  ui --> helper["HomebrewUpgradeHelper"]
```

## Trying it
```bash
brew install --cask homebrew-app
```

## Cost and gotchas
macOS only, AGPL-3.0 license.
Options are set in `brew.env`: shell aliases and variables are ignored.

## What it is not
It is not a replacement for Homebrew.
It cannot be used on Linux.

## Alternatives
No alternative named in the README.

## For you
Skip it: you already manage your packages from the terminal, and the app is macOS only.
