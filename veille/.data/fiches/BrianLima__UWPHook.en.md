# BrianLima/UWPHook

> **Windows utility** that adds Microsoft Store and Game Pass games to Steam.

## The problem
Steam does not see UWP apps and does not show the game being played.

## What it actually does
Lists the installed UWP and Game Pass apps through a PowerShell script.
Exports the selection as Steam shortcuts.
Can download artwork from SteamGridDB.

## How it is wired
```mermaid
flowchart TD
  GW["GamesWindow.xaml.cs"] --> AM["AppManager.cs"]
  AM --> SCM["ScriptManager.cs"]
  SCM --> PS["GetAUMIDScript.ps1"]
  GW --> SM["SteamManager.cs"]
  SM --> SG["SteamGridDbApi.cs"]
```

## Trying it
No documented command. Download the latest version, load the apps, then export to Steam.

## Cost and gotchas
Free; a SteamGridDB key is needed for artwork.
The author warns that any change by Valve or Microsoft can break it.

## What it is not
Does not make every game compatible.
Windows only.

## Alternatives
None named in the README.

## For you
Skip it: a gamer convenience on Windows, with no professional use.
