# Gineticus/PoeRedux

> **Windows application** that patches the display of Path of Exile 1 and 2.

## The problem
The game limits zoom and shows fog, particles and shadows that cannot be turned off.
Editing the files by hand is risky.

## What it actually does
Applies patches: zoom, revealed minimap, health bars, disabled effects.
Backs up the original bytes before each write and allows restoring.
The Avalonia interface triggers a patch engine that reads the game index.

## How it is wired
```mermaid
flowchart TD
  MV["MainWindow.axaml"] --> VM["MainWindowViewModel.cs"]
  VM --> PR["PatchRunner.cs"]
  PR --> BM["BackupManager.cs"]
  PR --> GI["GameIndex.cs"]
  PR --> PC["PatchCatalog.cs"]
  PT["PatchTests.cs"] --> PR
```

## Trying it
No documented command: download `PoeRedux-win-x64.exe` from the Releases and run it.

## Cost and gotchas
Windows 10 (2004) or later. Modifies game files: risk of account sanction, not addressed by the README.
Verifying the files undoes the patches.

## What it is not
Not an official studio tool.
Not without effect on fairness: revealed minimap and health bars give an advantage.

## Alternatives
None cited in the README.

## For you
Skip: game modifier unrelated to your job, with a risk to the account.
