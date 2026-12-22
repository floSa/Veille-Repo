# GRAnimated/MinecraftLCE

> **Decompilation in progress** of Minecraft Nintendo Switch Edition v1.0.17, for reverse-engineering enthusiasts.

## The problem
The code of the abandoned Legacy Console Edition is not available.

## What it actually does
Reconstructs C++ sources meant to match the original binary, compiled with Clang.
Ports symbols from the Wii U version using IDA and Ghidra scripts.
Supplies no assets: you cannot play with it.

## How it is wired
```mermaid
flowchart TD
  T2["tools/ida"] --> D1["data_symbols.csv"]
  D1 --> W["src/Minecraft.World"]
  C["src/Minecraft.Client"] --> W
  C --> J["4JLibraries_Source"]
  B["tools/build.py"] --> TC["ToolchainNX64.cmake"]
  TC --> C
```

## Trying it
No command in the README, which points to `BUILDING.md`.

## Cost and gotchas
You have to extract the `main` binary of version v1.0.17 yourself. No licence declared, and the code derives from a proprietary game.

## What it is not
Not a playable game or a finished project. The official Java Edition mappings are excluded. Non clean-room projects have already been taken down.

## Alternatives
None named in the README.

## For you
Skip: unrelated to data, and legally fragile to reuse.
