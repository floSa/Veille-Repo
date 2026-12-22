# Community-A-4E/community-a4e-c

> **Aircraft mod** of the A-4E Skyhawk for the DCS World simulator, free and community-made.

## The problem
DCS World does not offer this light attack aircraft in this community mod without installing it yourself.
A bad installation breaks module recognition or the integrity check in multiplayer.

## What it actually does
It adds a clickable cockpit, an external flight model, carrier landing, in-flight refueling and many radio and radar systems.
Lua scripts for the cockpit, a flight model in C++ compiled into `Scooter.dll`.
A PDF manual and kneeboard are provided.

## How it is wired
```mermaid
flowchart TD
  ENT["A-4E-C/entry.lua"] --> DEV["devices.lua"]
  DEV --> SYS["Cockpit/Scripts/Systems"]
  FMS["ExternalFM/FM"] --> DLL["bin/Scooter.dll"]
  DLL --> SYS
  SYS --> SND["A-4E-C/Sounds"]
  ENT --> WPN["A4E_Weapons.lua"]
```

## Trying it
No documented command: download the release and copy the folder into `Saved Games\DCS`.

## Cost and gotchas
About 1 GB, DCS World required. Never copy into the game's installation folder.
Incompatible with some helicopter mods; no declared license.

## What it is not
It is not an official Eagle Dynamics module.
The GitHub repository is not the package to install.

## Alternatives
No alternative named in the README.

## For you
Skip it: a flight simulation mod, outside any data or AI use.
