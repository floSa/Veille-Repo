# dpadGuy/SalsaNOW

> **C# Windows application that prepares a cloud gaming environment.**

## The problem
Preparing a remote gaming machine at each session is repetitive.
The README does not state it.

## What it actually does
According to the code: `Program.cs` chains application installation, Steam launch and background tasks.
The README only contains links.

## How it is wired
```mermaid
flowchart TD
  P["publish.bat"] --> S["SalsaNOW.sln"]
  S --> PR["Program.cs"]
  PR --> SE["SalsaSettings.cs"]
  PR --> I["AppInstaller"]
  PR --> ST["SalsaSteamLauncher"]
  PR --> B["BackgroundTasks"]
```

## Trying it
No documented command; an update executable is offered on an external site.

## Cost and gotchas
May depend on closed proprietary software, and the executable comes from an external domain: be wary.
Check that your gaming service's terms allow its use.

## What it is not
Not a cloud gaming service.
Pull requests are disabled.

## Alternatives
None named in the README.

## For you
Skip it: unrelated to data, and too poorly documented to run a binary with confidence.
