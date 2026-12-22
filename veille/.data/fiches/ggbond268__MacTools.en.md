# ggbond268/MacTools

> Native **toolbox** for the macOS menu bar, extensible with plugins, for Mac users.

## The problem
Windows, clipboard, screenshots, display and cleanup each require their own utility.
These tools overlap in the menu bar and are configured separately.

## What it actually does
A single application offers a command palette, an action grid, encrypted clipboard history and annotated screenshots.
It adjusts brightness, per-application volume, window layouts and system settings, with reversible profiles.
Workflows, saved scripts and Apple Shortcuts are triggered by keyboard shortcuts or trackpad gestures.
Installable plugins extend the whole.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> M["MenuBarStatusItemController.swift"]
  M --> H["PluginHost.swift"]
  H --> P["DynamicPluginManager.swift"]
  U --> S["GlobalShortcutManager.swift"]
  U --> G["ActionGridOverlayController.swift"]
  U --> A["AutomationController.swift"]
  P --> C["ClipboardHistoryController.swift"]
```

## Trying it
No installation command in the README excerpt.

## Cost and gotchas
Free, macOS only (14 minimum for screenshots, 15 for recording and per-application volume). Several system permissions are requested, including screen recording and full disk access for some features.

## What it is not
Not a cross-platform tool. Some features, such as closed-lid mode, are announced as experimental.
Translation goes through an OpenAI-compatible service, to be supplied yourself.

## Alternatives
None cited in the README as an alternative (Thaw / Ice appear there only as attribution).

## For you
Keep an eye on it if you work on a Mac, since it groups many utilities, but it brings nothing specific to data or MLOps work.
