# andrewmd5/Borderless-Gaming

> **Windows utility** that displays windowed games in borderless fullscreen.

## The problem
Exclusive fullscreen makes switching to another window slow or unstable.

## What it actually does
Detects game processes and modifies their windows to fill the screen.
Manages favourites and automatic startup.
WinForms interface with translations, including French.

## How it is wired
```mermaid
flowchart TD
  PROG["Program.cs"] --> FORMS["Forms"]
  FORMS --> PW["ProcessWatcher.cs"]
  PW --> MAN["Manipulation.cs"]
  PW --> CFG["Config.cs"]
  PROG --> SYS["AutoStart.cs"]
```

## Trying it
No command documented: buy it on Steam, or clone then build "Release" in Visual Studio 2017.

## Cost and gotchas
Paid on Steam; building from source (GPL-2.0) is free but requires Windows and Visual Studio.

## What it is not
It is not a performance optimiser.
The last push dates from September 2025.

## Alternatives
None named in the README.

## For you
Skip: gaming comfort, unrelated to data, AI or MLOps.
