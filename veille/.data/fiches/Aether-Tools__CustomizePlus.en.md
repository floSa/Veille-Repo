# Aether-Tools/CustomizePlus

> **Dalamud plugin** that modifies the bones of Final Fantasy XIV characters in game.

## The problem
The game's character creator limits which proportions can be adjusted.

## What it actually does
Applies bone manipulations during play.
Organises everything into profiles, templates and armatures, with an editing window.
Communicates with other plugins over IPC, including Penumbra.

## How it is wired
```mermaid
flowchart TD
A1["CustomizePlus.cs"] --> A2["ServiceManagerBuilder.cs"]
A2 --> P["ProfileManager.cs"]
P --> T["TemplateManager.cs"]
P --> AR["ArmatureManager.cs"]
UI["MainWindow.cs"] --> P
API["CustomizePlusIpc.cs"] --> P
```

## Trying it
No command: add an Aether Tools or Sea of Stars Dalamud repository, then install from the manager.

## Cost and gotchas
You need the game and Dalamud; third-party plugins may breach the publisher's terms.
Do not use this repository's `repo.json`.

## What it is not
Not affiliated with Square Enix.
Support goes through Discord, not through issues.

## Alternatives
None named in the README.

## For you
Skip, because it is a cosmetic game plugin.
