# RoversX/LaunchNext

> App launcher that brings back the vanished Launchpad, for macOS Tahoe users.

## The problem
macOS Tahoe removed the classic Launchpad.
Folders, positions and personal organisation are lost.

## What it actually does
It imports the old Launchpad's SQLite database to recreate folders and positions.
It offers fuzzy search, hot corners, trackpad gestures and compact or full-screen display.
A CLI and TUI interface lets you manage the layout.
It updates itself and backs up the layout.

## How it is wired
```mermaid
flowchart TD
  imp["NativeLaunchpadImporter.swift"] --> store["AppStore.swift"]
  view["LaunchpadView.swift"] --> store
  set["SettingsView.swift"] --> store
  search["FuzzyMatcher.swift"] --> view
  cli["LaunchNextCLI.swift"] --> store
  up["SwiftUpdater.swift"] --> view
```

## Trying it
```bash
brew tap RoversX/homebrew-tap
brew install --cask launchnext
```

## Cost and gotchas
Free; macOS 26 or later, Xcode 26 to compile.
The Apple signature may not be renewed, requiring you to lift the quarantine.

## What it is not
Not a cross-platform launcher.
Native gestures are announced as experimental.

## Alternatives
- LaunchNow: the original project, under the same GPL-3.0 licence, from which this one is derived.

## For you
Skip: macOS interface comfort, unrelated to data or MLOps.
