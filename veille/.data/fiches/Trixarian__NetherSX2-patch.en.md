# Trixarian/NetherSX2-patch

> **Retouched version** of a PS2 emulator for Android, aimed at phone gamers.

## The problem
The original app contains ads, hidden settings and ageing game databases.

## What it actually does
Continues NetherSX2: removes the advertising services and fixes RetroAchievements notifications.
Updates the game database, widescreen patches and controller support.
Judging from the code, the scripts decompile the APK, apply the patches, then rebuild and re-sign.

## How it is wired
```mermaid
flowchart TD
  EX["decomp/Extract.bat"] --> P1["patches/patch_ra_host.py"]
  EX --> P2["patches/patch_root_storage.py"]
  P1 --> HK["decomp/Hackify.bat"]
  P2 --> HK
  GC["gamedb-convert.py"] --> GI["GameIndex yaml"]
  HK --> PK["decomp/Pack.bat"]
  GI --> PK
```

## Trying it
No command documented. Download the `NetherSX2-v2.1-4248.apk` APK and install it on the device.

## Cost and gotchas
Free. Older versions must be uninstalled: export saves and memory cards first.
A PS2 BIOS and the games still have to be supplied by the player.

## What it is not
It is not an emulator written from scratch: it is a modification of an existing app without its sources.
The repository's Unlicense licence says nothing about the rights over the modified app.

## Alternatives
None named in the README as a replacement, apart from AetherSX2, the original base.

## For you
Skip, since it is a game emulator patch unrelated to data or AI.
