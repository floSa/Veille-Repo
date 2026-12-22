# HSLix/LixAssistantLimbusCompany

> **Automation assistant** for the game Limbus Company on PC, for its players.

## The problem
The game's repetitive tasks take time every day.

## What it actually does
Recognises screens by image and OCR, then drives mouse and keyboard.
Automates experience, thread and mirror dungeon, with team rotation.
An agent layer exposed over MCP is used to create or repair workflows.

## How it is wired
```mermaid
flowchart TD
  GUI["gui.py"] --> APP["application.py"]
  APP --> RT["runtime.py"]
  RT --> REC["recognition.py et ocr.py"]
  RT --> CTL["control.py"]
  MCP["mcp_server.py"] --> RT
  FIX["agent_repair.py"] --> RT
```

## Trying it
No documented command: download `LALC.zip`, unzip and run `LixAssistantLimbusCompany.exe`.

## Cost and gotchas
Windows and the game on Steam. The MirrorChan download channel requires a CDK.
Automating a game may breach its terms of use.

## What it is not
It is not a game modification.
Combat is only semi-automatic.

## Alternatives
AhabAssistantLimbusCompany: another fully automatic PC script.
MAALimbusCompany: MAA version for Android emulators.

## For you
Skip, unless you are curious about agent-based workflow repair, since the use remains a game.
