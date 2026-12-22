# Reloaded-Project/Reloaded-II

> C# mod loader and manager using DLL injection, for native games.

## The problem
Modding a native game without a common tool means hacking together injection and mod management for each title.

## What it actually does
It injects mods into x86 and x64 games and manages them from a WPF interface, with built-in updates. The logic is separated from the interface and covered by tests.

## How it is wired
```mermaid
flowchart TD
  UI["Reloaded.Mod.Launcher"] --> LIB["Launcher.Lib"]
  LIB --> UPD["Loader.Update"]
  TST["Loader.Tests"] --> LIB
  PUB["Publish.Reloaded.Release.ps1"] --> UI
  DOC["docs + mkdocs.yml"] --> LIB
```

## Trying it
No command documented in the README; see its Quick Start Guide.

## Cost and gotchas
Free, GPL-3.0. DLL injection may trigger an antivirus or anti-cheat.

## What it is not
It is not a collection of mods, nor a tool made for protected online games.

## Alternatives
None named in the README.

## For you
Skip: game modding, outside the data and MLOps field.
