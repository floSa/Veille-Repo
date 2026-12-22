# GaloisInc/elf-edit

> **Haskell library** to read, modify and rewrite ELF files.

## The problem
The original `elf` package reads ELF files but cannot write them back.

## What it actually does
Fork that adds modification and serialisation, at the cost of incompatibility with the original.
A high-level type relies on `Prim` structures, with per-architecture relocations.

## How it is wired
```mermaid
flowchart TD
  E["Data/ElfEdit.hs"] --> H["HighLevel/Types.hs"]
  H --> G["HighLevel/Get.hs"]
  H --> L["HighLevel/Layout.hs"]
  G --> F["Prim/File.hs"]
  L --> F
  E --> R["Relocations/X86_64.hs"]
```

## Trying it
No documented command.

## Cost and gotchas
Requires a Haskell environment; no usage documentation in the README.

## What it is not
Not a drop-in replacement for the `elf` package: the API differs.
Not a command-line tool.

## Alternatives
Not documented.

## For you
Skip: binary manipulation in Haskell, outside the data and AI field.
