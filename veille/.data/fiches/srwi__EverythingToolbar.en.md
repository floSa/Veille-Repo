# srwi/EverythingToolbar

> Instant **file search** in the Windows taskbar, powered by Everything.

## The problem
Windows search is slow.
Everything is fast but is not integrated into the taskbar.

## What it actually does
Adds a search box or icon to the taskbar, with filters, regex and custom actions.
Queries the Everything service over IPC; preview possible via QuickLook or Seer.
Two modes: launcher (Windows 11) or deskband (Windows 10).

## How it is wired
```mermaid
flowchart TD
  EXP["Explorer Windows"] --> DB["EverythingToolbar.Deskband"]
  LA["EverythingToolbar.Launcher"] --> UI["vues WPF"]
  DB --> UI
  UI --> SE["sous-système de recherche"]
  SE --> SDK["EverythingSDK"]
  SDK --> SV["service Everything"]
```

## Trying it
```bash
winget install srwi.everythingtoolbar.launcher
```

## Cost and gotchas
Windows 10 or 11, .NET Desktop Runtime 8.0 and Everything 1.4.1 or later (the Lite version will not do).

## What it is not
Not a search engine: without Everything, it does nothing.
Does not work on Linux or macOS.

## Alternatives
None named in the README.

## For you
Skip for professional monitoring: a Windows desktop convenience, unrelated to data.
