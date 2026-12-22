# PunishXIV/Splatoon

> **Dalamud plugin** that displays on-screen markers and triggers for FFXIV players.

## The problem
Some combat mechanics are hard to perceive, especially for players with limitations.

## What it actually does
Places markers of various shapes and colours, with display conditions.
Reads game data from memory, compiles scripts on the fly and exposes a Web API.
No preset installed by default; official scripts update themselves.

## How it is wired
```mermaid
flowchart TD
  mem["Splatoon/Memory"] --> struct["Splatoon/Structures"]
  struct --> gui["Splatoon/Gui"]
  duties["SplatoonScripts/Duties"] --> scripting["SplatoonScripting"]
  scripting --> gui
  presets["Presets/"] --> ser["Serializables"]
  ser --> gui
```

## Trying it
```bash
# dans le chat du jeu, après ajout du dépôt https://love.puni.sh/ment.json
/xlsettings
/xlplugins
```

## Cost and gotchas
You need FFXIV, FFXIVQuickLauncher and Dalamud. Commercial use forbidden according to the README.
Third-party tools may breach the game's rules; the README advises against streaming your screen.

## What it is not
Not an official product of the game.
Not a tool invisible to others with a guarantee of no consequence for the account.

## Alternatives
None named in the README.

## For you
Skip: video game assistance, unrelated to data or AI.
