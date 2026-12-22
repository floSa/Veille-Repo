# Pathoschild/SMAPI

> **Mod loader** and API for the game Stardew Valley, aimed at players and modders.

## The problem
Without a loader, code mods cannot exist, and a broken mod can crash the game.

## What it actually does
Loads mods at startup and exposes APIs and events to them, without modifying game files.
Rewrites the mods' compiled code for compatibility across Windows, macOS and Linux.
Catches errors, disables obsolete mods and checks for updates.
Backs up saves every day and keeps ten of them.

## How it is wired
```mermaid
flowchart TD
  SLN["SMAPI.slnx"] --> SM["src/SMAPI"]
  SLN --> SW["src/SMAPI.Web"]
  SM --> TK["src/SMAPI.Toolkit"]
  SM --> CC["src/SMAPI.Mods.ConsoleCommands"]
  SW --> TK
  SW --> BG["BackgroundService.cs"]
```

## Trying it
No documented command. Follow the player guide linked in the README.

## Cost and gotchas
Free, but the Stardew Valley game is required.

## What it is not
It is not a content mod or a generic modding framework.
The LGPL-3.0 licence requires sharing changes to the library.

## Alternatives
None named in the README.

## For you
Skip, since this is game modding, with no data or AI application.
