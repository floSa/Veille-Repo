# Whisky-App/Whisky

> **macOS interface** around Wine to launch Windows software and games on a Mac.

## The problem
Configuring Wine on Apple Silicon by hand is difficult.

## What it actually does
A SwiftUI interface creates and manages "bottles" in which to install Windows applications.
The logic is in `WhiskyKit`; a `WhiskyCmd` command and a thumbnail extension reuse it.
Relies on CrossOver 22.1.1 and Apple's Game Porting Toolkit.

## How it is wired
```mermaid
flowchart TD
  CV["ContentView.swift"] --> VM["BottleVM.swift"]
  VM --> BOT["Bottle.swift"]
  BOT --> WINE["Wine.swift"]
  SET["SetupView.swift"] --> INS["WhiskyWineInstaller.swift"]
  CMD["WhiskyCmd/Main.swift"] --> BOT
```

## Trying it
```bash
brew install --cask whisky
```

## Cost and gotchas
Apple Silicon chip and macOS Sonoma 14.0 or later. No longer maintained: applications may stop working at any time.

## What it is not
Not a Windows virtual machine.
No fix to expect: repository archived.

## Alternatives
CrossOver (CodeWeavers): a maintained solution that Whisky builds on, endorsed by the README.

## For you
Skip: archived and unrelated to data.
