# BrandonKowalski/slot

> **Game Boy-centred console interface for the Anbernic RG SP.**

## The problem
The author wanted to recapture the feel of a GBA SP on a recent handheld.

## What it actually does
A Rust interface that launches GBA, GBC and GB games with existing emulation cores such as mGBA and gpSP. Scripts start it on the device; a web tool and a guide come with it. The front end was written by Claude and reviewed by the author.

## How it is wired
```mermaid
flowchart TD
  CARD["card/System"] --> SLOT["crates/slot"]
  SLOT --> UI["slot-ui"]
  UI --> GFX["slot-gfx"]
  SLOT --> STORE["slot-store"]
  SLOT --> RETRO["slot-retro"]
  RETRO --> MGBA["cores/mgba"]
  RETRO --> GPSP["cores/gpsp"]
```

## Trying it
No command documented: the README points to the guide on slot-cfw.fyi.

## Cost and gotchas
You need an Anbernic RG SP. ROMs must be uncompressed: neither `.zip` nor `.7z`.

## What it is not
It is not a new emulator or a multi-console system. No ROM is mentioned as provided.

## Alternatives
None named: mGBA and gpSP are the cores used.

## For you
Skip, because it is a hobby project for one specific console, with no data or AI value.
