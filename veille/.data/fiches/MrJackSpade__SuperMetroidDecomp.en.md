# MrJackSpade/SuperMetroidDecomp

> A rewrite of Super Metroid in Godot, playable on Windows, Linux and Android, with your own ROM.

## The problem
The original game is limited to the console or to emulation, with no widescreen or modern options.

## What it actually does
A Godot game written from scratch that reproduces the original frame by frame, validated by gameplay recordings. No game asset is shipped: an extractor creates images, sounds and data from your NTSC v1.0 ROM. It adds widescreen, dynamic lighting, a mod menu, a randomizer, three control styles and translations.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  A["Ta ROM Super Metroid"] --> B["extractor/"]
  B --> C["Assets en formats ouverts"]
  C --> D["godot/ Rebirth"]
  D --> E["Mods"]
```

## Trying it
```bash
tar -xzf SuperMetroid-Rebirth-linux-x86_64.tar.gz
git config lfs.fetchexclude ""
git lfs pull
```

## Cost and gotchas
Free, but you must supply the ROM yourself. No license declared: code reuse rights unclear. Test fixtures in Git LFS.

## What it is not
Not a turnkey game: a specific ROM is required, other versions and patched ROMs are not supported. Repository created the day before the catalog.

## Alternatives
No alternative named.

## For you
Ignore: retro game project unrelated to your work, and without a clear license.
