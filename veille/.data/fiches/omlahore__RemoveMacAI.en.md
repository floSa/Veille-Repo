# omlahore/RemoveMacAI

> **macOS app and CLI** that disable Apple Intelligence and delete its models.

## The problem
Apple Intelligence settings are scattered, and its models take up disk space.

## What it actually does
Turns off Siri, Writing Tools and other features, deletes the models and blocks their re-download.
Also turns off analytics, ads and background updates of other applications.
Shows each change before applying it and keeps a log to undo.
Exports a configuration profile for an MDM.

## How it is wired
```mermaid
flowchart TD
  APP["AppModel.swift"] --> ENG["Engine.swift"]
  CLI["main.swift"] --> ENG
  ENG --> CAT["Catalog.swift"]
  ENG --> TW["Tweaks.swift"]
  ENG --> ST["Storage.swift"]
  TW --> UAF["UAF.m"]
```

## Trying it
```bash
brew install omlahore/tap/removemacai
removemacai status
removemacai apply --preset recommended --dry-run
removemacai revert
```

## Cost and gotchas
Free (MIT); Pro from $2.99 per month for automatic maintenance. Apple silicon required. App not notarised; unavailable simulators and Time Machine snapshots are deleted without going through the trash.

## What it is not
It is not an uninstaller for Apple's system apps.
Dictation is kept, but apps using Apple's on-device models stop working.

## Alternatives
- pared (4evy): the initial work the tool builds on.

## For you
Watch: useful if you are reclaiming disk space on a Mac, avoid if you develop with Foundation Models.
