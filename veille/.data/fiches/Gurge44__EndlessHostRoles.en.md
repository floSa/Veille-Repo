# Gurge44/EndlessHostRoles

> **Among Us mod** adding hundreds of roles, installed only on the host.

## The problem
Among Us games get repetitive with only the base roles.
Forcing a mod on all players slows games down.

## What it actually does
Adds more than 450 roles and modifiers and 16 game modes.
Hooks into the game code through BepInEx patches; each role inherits from a common class.
Offers chat commands and VIP, moderator and administrator rights.

## How it is wired
```mermaid
flowchart TD
  MAIN["Main.cs"] --> PAT["Patches"]
  MAIN --> CR["CustomRoles.cs"]
  CR --> RB["Roles/RoleBase.cs"]
  RB --> RS["Roles/Standard"]
  MOD["Modules"] --> RB
  MAIN --> GM["Gamemodes"]
```

## Trying it
No documented command: follow the manual guide on the wiki or the video, then replace `EHR.dll` in `BepInEx/plugins` for test versions.

## Cost and gotchas
Requires Among Us on PC and BepInEx. Free, no account.
May break with every game update.

## What it is not
Not a cheat according to the author, but an addition of roles.
Not affiliated with Innersloth.

## Alternatives
None cited in the README.

## For you
Skip: video game content, of no interest for data or MLOps.
