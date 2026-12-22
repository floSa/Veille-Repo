# mhaeuser/Battery-Toolkit

> **macOS utility** limiting battery charge, for Apple Silicon Macs.

## The problem
Keeping a battery always at 100 % wears it out faster, and Apple's setting cannot be configured.

## What it actually does
Sets an upper (at least 50 %) and a lower (at least 20 %) charge limit.
Lets you cut off the adapter without unplugging it and order charging or stopping from the menu bar.
A privileged daemon drives the SMC controller and authenticates the commands.

## How it is wired
```mermaid
flowchart TD
  ad["BTAppDelegate.swift"] --> ac["BTActions.swift"]
  ac --> dx["BTDaemonXPCClient.swift"]
  dx --> xs["BTDaemonXPCServer.swift"]
  xs --> bd["BTDaemon.swift"]
  bd --> ps["BTPowerState.swift"]
  ps --> smc["SMCComm.swift"]
```

## Trying it
```bash
brew tap mhaeuser/mhaeuser
brew install battery-toolkit
```

## Cost and gotchas
Free, BSD-3-Clause. Not notarised by Apple: you have to allow it to open manually.
Disable macOS optimised charging; the limit does not hold with the Mac off or during a restart.

## What it is not
Not compatible with Intel. Archived repository: no fixes to expect as macOS evolves.

## Alternatives
None named in the README.

## For you
Ignore: an archived repository with a privileged daemon, an unnecessary risk on a work machine.
