# bryanthaboi/gen1recomp

> Native LÖVE2D recreation of Pokémon games, fed by a ROM supplied by the player.

## The problem
Replaying these games with zoom, mods and online play otherwise requires an emulator and its limits.

## What it actually does
Engine and map behavior hand-written in Lua, based on the pret disassemblies.
On first launch, the ROM is verified by SHA-1, its data is decoded into a private cache, then released.
Audio synthesized at runtime. Gen 2 still under construction, GBA games in beta.

## How it is wired
```mermaid
flowchart TD
  rom["ROM File"] --> imp["ROM Importer"]
  imp --> val["SHA-1 Validator"]
  imp --> dec["Game Data Decoder"]
  dec --> cache[("Generated Cache")]
  cache --> launch["Game Launcher"]
  launch --> eng["Game Engine"]
  eng --> ren["Game Renderer"]
```

## Trying it
No command documented in the README: download the release, launch it, supply a `.gb`, `.gbc` or `.gba` ROM.

## Cost and gotchas
Free, but you must own a canonical US ROM. Windows Defender may flag the executable, a false positive according to the author; a site imitating the project serves malicious ads.

## What it is not
Neither an emulator nor an assembly recompilation, and no ROM is included.
The license is not identified and the status with respect to rights holders is not documented.

## Alternatives
No alternative named in the README.

## For you
Skip: a game project, with a legal risk and no data or AI contribution.
