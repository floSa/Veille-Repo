# pret/pokefirered

> **Decompilation** of Pokémon FireRed and LeafGreen into C code that recompiles identically.

## The problem
Understanding or modifying a game from the binary alone is very laborious.

## What it actually does
The C code and data (maps, scripts, graphics, sounds) rebuild byte-for-byte identical ROMs, verified by SHA1, including the revisions and Switch versions.

## How it is wired
```mermaid
flowchart TD
  H["Makefile"] --> I["tools/gbagfx"]
  H --> J["tools/mid2agb"]
  A["src"] --> H
  D["data/maps"] --> H
  H --> K["ld_script.ld"]
  K --> L["firered.sha1"]
```

## Trying it
No command in the README; see INSTALL.md.

## Cost and gotchas
No declared license, and the content belongs to its rights holders: legal risk for any redistribution.

## What it is not
It is not a game to download or a free engine.

## Alternatives
Not documented: the README only points to the other pret projects.

## For you
Skip it for work, for lack of a license; hash verification is a good example of a reproducible build.
