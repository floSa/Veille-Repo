# Parcoil/Sparkle

> **Windows optimisation tool** with reversible tweaks, for those who want to slim down their PC.

## The problem
Windows ships with superfluous applications, services and telemetry.

## What it actually does
Applies 40 reversible tweaks through PowerShell scripts.
Cleans temporary files and caches, changes DNS, batch-installs applications.
Creates restore points and shows system status.

## How it is wired
```mermaid
flowchart TD
  H["pages/Tweaks.tsx"] --> F["preload/index.ts"]
  F --> A["main/index.ts"]
  A --> B["tweakHandler.ts"]
  B --> C["powershell.ts"]
  C --> J["apply.ps1"]
  C --> K["unapply.ps1"]
```

## Trying it
```powershell
irm https://getsparkle.net/get | iex
```

## Cost and gotchas
Administrator rights required, beta version, unsigned executable. The command runs a remote script without review: back up first.

## What it is not
No guaranteed performance gain: it depends on the hardware.
No CI/CD to date.

## Alternatives
CTT WinUtil: a lighter PowerShell alternative, without Electron.

## For you
Skip: modifying the system with a remote script under administrator rights is too risky for a workstation.
