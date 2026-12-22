# trey-a-12/LaunchBack

> **A reimplementation of the classic Launchpad** for macOS 26, for users who miss it.

## The problem
macOS Tahoe replaced Launchpad's full-screen grid with a Spotlight drawer.

## What it actually does
Displays installed applications in a grid, in SwiftUI, independently of Spotlight.
Beta version 1.1.0 adds manual and alphabetical sorting.
Folders and app hiding are still planned.

## How it is wired
```mermaid
flowchart TD
  A["LaunchBackApp.swift"] --> B["ContentView.swift"]
  C["LaunchBack.entitlements"] --> A
  D["project.pbxproj"] --> A
  E["LaunchBackUITests"] --> B
  F["LaunchBackTests"] --> B
  D --> G["DMG"]
```

## Trying it
```bash
xattr -d com.apple.quarantine LaunchBack.app
```

## Cost and gotchas
The command removes the quarantine that macOS applies: the README claims it is a false positive, verify that yourself.
No license declared.

## What it is not
It is neither reassuringly signed nor complete: folders are missing.

## Alternatives
None named for this need.

## For you
Skip it, because bypassing quarantine for a desktop convenience is not worth the risk.
