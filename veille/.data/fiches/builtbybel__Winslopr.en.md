# builtbybel/Winslopr

> Windows tool that tunes the system through readable, reversible tweaks.

## The problem
Tuning Windows means the registry, group policies or scripts found on forums.
One-click optimizers change everything without saying so.

## What it actually does
Presents categorized, inspectable settings: interface, taskbar, privacy, AI, explorer, gaming.
Each setting is reversible.
Ini files and PowerShell scripts in `plugins/` and `store/` extend the features.
The README served here is about FluentTweaker, the successor.

## How it is wired
```mermaid
flowchart TD
  APP["App.xaml.cs"] --> VIEWS["Views"]
  VIEWS --> FEAT["FeatureLoader"]
  INI["Wintweak2.ini"] --> FEAT
  PLUG["plugins ps1"] --> FEAT
  STORE["store"] --> PLUG
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, WinUI 3 interface on Windows. The repository's code is stored in a folder named "Archived".
Reread the scripts before applying them: they modify the system.

## What it is not
Not a game booster: the author refuses FPS promises.
No declared license, so no right to reuse the code.

## Alternatives
FluentCleaner, a sister project by the same author, geared toward cleaning rather than tweaking.

## For you
Skip: Windows workstation comfort, and the project continues elsewhere.
