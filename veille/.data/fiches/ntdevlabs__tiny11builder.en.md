# ntdevlabs/tiny11builder

> **Windows application** that builds a slimmed-down Windows 11 ISO, for people who pick the components.

## The problem
Windows 11 installs many applications and features that are useless on a test VM.

## What it actually does
You pick an official image and what to keep; the engine mounts the image with DISM, removes components and edits the registry offline.
Three profiles: Tiny11, Custom and Core (disposable VMs).
Reusable recipes; the source media is not modified.

## How it is wired
```mermaid
flowchart TD
  U["MainWindow"] --> F["OperationFlow.cs"]
  F --> B["BuildEngine.cs"]
  D["OfficialImageDownloader.cs"] --> B
  B --> P["BuildExecutionPlan.cs"]
  B --> Dm["DismClient.cs"]
  B --> R["OfflineRegistry.cs"]
  X["UnattendBuilder.cs"] --> B
```

## Trying it
No command: download the ZIP, extract, open `Tiny11Builder.exe` as administrator.

## Cost and gotchas
The Windows licence is on you. 22H2 images or later. Core disables Defender and cannot be updated. No licence declared.

## What it is not
Not an official Microsoft distribution.
Advanced removals can break Windows; test in a VM.

## Alternatives
not documented

## For you
Watch: useful for lightweight Windows test VMs, not for a workstation or production.
