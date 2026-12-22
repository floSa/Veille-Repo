# fif7y/dimble

> **Menu bar icon manager** for macOS 27, free and without telemetry.

## The problem
The menu bar overflows with icons, sometimes hidden by the notch.
You want to hide them without losing them.

## What it actually does
Three sections (visible, hidden, always hidden) are set in an editor or by ⌘-dragging.
Icons come back on hover, click, shortcut or in a searchable panel.
It handles screens separately, as well as application launchers.

## How it is wired
```mermaid
flowchart TD
  APP["PelmetApp.swift"] --> ST["AppState.swift"]
  ST --> ENG["MenuBarEngine.swift"]
  ENG --> ENUM["ItemEnumerator.swift"]
  ENG --> MOV["ItemMover.swift"]
  MOV --> PLAN["MovePlan.swift"]
  HK["HotkeyManager.swift"] --> ST
```

## Trying it
```bash
brew install --cask fif7y/tap/dimble
swift test --package-path Packages/PelmetCore
```

## Cost and gotchas
Free, macOS 27 required. Accessibility access is needed, screen recording optional. Hiding relies on a private Apple API that an update can remove.

## What it is not
Not compatible with older versions of macOS. Some system icons remain impossible to hide.

## Alternatives
None cited in the README.

## For you
Ignore it for data and AI, unless your Mac menu bar overflows.
