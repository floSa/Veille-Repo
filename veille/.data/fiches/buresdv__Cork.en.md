# buresdv/Cork

> **SwiftUI graphical interface** for Homebrew, aimed at macOS users.

## The problem
Knowing which packages were installed deliberately, what they depend on, and updating them one by one is tedious on the command line.

## What it actually does
Lists packages, distinguishes deliberate installs from dependencies and allows selective updates.
Manages Homebrew services, clears the cache, updates from the menu bar and lets you tag packages.
Views query the package models, which launch `brew` and read its output.

## How it is wired
```mermaid
flowchart TD
  A1["Cork/CorkApp.swift"] --> A2["Cork/ContentView.swift"]
  A2 --> A3["Sidebar View.swift"]
  A3 --> M1["Modules/Packages/PackagesModels"]
  M1 --> L1["Brew Interface.swift"]
  L1 --> M2["Shell Commands.swift"]
  A1 --> A4["Settings View.swift"]
  A4 --> M3["Modules/Shared/Defaults"]
```

## Trying it
```bash
git clone https://github.com/buresdv/Cork.git && cd Cork && git checkout ; mise exec tuist@4.208.0 -- tuist install && mise exec tuist@4.208.0 -- tuist generate --no-binary-cache
```

## Cost and gotchas
Precompiled binary at 25 €, or free if you contribute. Building requires macOS Ventura, Xcode 16, Git, Homebrew and Tuist via Mise.
You must choose the `Self-Compiled` scheme, otherwise a license is requested.

## What it is not
It is not a replacement for Homebrew: it drives it.
No Linux or Windows version is described. The license is not recognized by GitHub, read it before reuse.

## Alternatives
None named in the README.

## For you
Useful only if you work on macOS and manage many packages; otherwise nothing to get from it for data work.
