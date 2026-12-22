# abduznik/Freegosy

> **Flutter client for browsing a RomM library and launching games in an emulator.**

## The problem
Downloading ROMs, configuring emulators and syncing saves is done by hand.

## What it actually does
Browses and filters the RomM library, downloads and launches games.
Installs and updates emulators, manages RetroArch cores and BIOS files.
Syncs saves in both directions.
A windowless mode exposes commands with JSON output.

## How it is wired
Diagram simplified from the fiche, no diagram provided.
```mermaid
flowchart TD
  CLI["mode headless"] --> APP["app Freegosy"]
  APP --> ROMM["serveur RomM"]
  APP --> DL["téléchargement des ROM"]
  APP --> EMU["émulateurs et RetroArch"]
  EMU --> SAVE["file de synchronisation"]
  SAVE --> ROMM
```

## Trying it
```bash
nix run github:abduznik/Freegosy
freegosy --headless doctor
```

## Cost and gotchas
A RomM server is indispensable.
Windows Defender may flag the unsigned executable; check the SHA-256 hash. Rights to ROMs and BIOS files are your responsibility.

## What it is not
Not an emulator nor a source of games.
Several emulators are only partially supported.

## Alternatives
No other repository named with a link; Argosy is cited as the Android equivalent.

## For you
Skip for work; the JSON output with return codes is nonetheless a good model for a CLI that an agent can drive.
