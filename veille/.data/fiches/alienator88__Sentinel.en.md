# alienator88/Sentinel

> macOS **interface** for controlling Gatekeeper, lifting quarantine and signing applications.

## The problem
macOS quarantine and signing commands are awkward in the terminal.

## What it actually does
Dragging an application takes it out of quarantine or signs it ad hoc; a Finder extension offers right-click. Built-in updates.

## How it is wired
```mermaid
flowchart TD
  A["SentinelApp.swift"] --> D["Dashboard.swift"]
  D --> DD["DropDelegates.swift"]
  DD --> S["Script.swift"]
  S --> G["Gatekeeper.swift"]
  F["FinderOpen.swift"] --> AG["AppGroupDefaults.swift"]
  AG --> ST["AppState.swift"]
```

## Trying it
```bash
brew install alienator88-sentinel
```

## Cost and gotchas
Development paused, with the author having no Mac. Lifting quarantine on unknown software removes a protection.

## What it is not
Neither an antivirus nor Apple notarisation.

## Alternatives
not documented

## For you
Skip: a paused project that weakens a protection for a gain the terminal already offers.
