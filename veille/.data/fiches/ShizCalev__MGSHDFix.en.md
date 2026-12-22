# ShizCalev/MGSHDFix

> **Unofficial fix** for the Metal Gear Solid Master Collection, for PC players.

## The problem
The collection has display, effects and gameplay flaws inherited from the port.
It handles wide resolutions poorly.

## What it actually does
This C++ ASI mod adds custom resolutions, ultrawide, SMAA and DualShock support.
It fixes a long list of bugs in MG1, MG2, MGS2 and MGS3 and restores effects from the PS2 version.
A separate configuration tool edits the settings.

## How it is wired
```mermaid
flowchart TD
  CT["ConfigTool/main.cpp"] --> CFG["config.cpp"]
  DLL["src/dllmain.cpp"] --> CFG
  DLL --> D3D["d3d11_api.cpp"]
  DLL --> GF["game_funcs.cpp"]
  D3D --> RES["resolution_scaling_fixes.cpp"]
  D3D --> SMA["mgs_smaa.cpp"]
  GF --> MG2["mg2_doors.cpp"]
```

## Trying it
Extract the latest release archive into the game folder, then launch the Config Tool. On Steam Deck or Linux, launch option:
```bash
WINEDLLOVERRIDES="wininet,winhttp=n,b" %command%
```

## Cost and gotchas
Free, but you need to own the game. On Linux, ProtonTricks is needed for the Config Tool.
Third-party sites with a similar name are not official.

## What it is not
It is not a Konami product.
The 16:9 HUD option remains experimental and causes visual defects.

## Alternatives
- MGSM2Fix: for MGS1 and the bonus content.
- MGSPatriotFix: for MGS4 and Peace Walker.
- MGSDeltaFix: for Metal Gear Solid Delta.

## For you
Skip professionally, since it is a video game mod unrelated to data or AI.
