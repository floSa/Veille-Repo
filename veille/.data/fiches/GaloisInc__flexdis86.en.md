# GaloisInc/flexdis86

> **x86 disassembler and assembler** in Haskell, for developers of binary analysis tools.

## The problem
Decoding x86 instructions by hand is long and error-prone.

## What it actually does
The `optable.xml` table is parsed into an OpTable.
`Disassembler.hs` uses it to decode the bytes.
The assembler allows round-trip testing.

## How it is wired
```mermaid
flowchart TD
  X["data/optable.xml"] --> P["OpTable/Parse.hs"]
  P --> T["OpTable.hs"]
  T --> D["Disassembler.hs"]
  B["ByteReader.hs"] --> D
  D --> R["tests/Roundtrip.hs"]
  A["Assembler.hs"] --> R
```

## Trying it
No documented command.

## Cost and gotchas
Requires a Haskell environment; usage is not documented.

## What it is not
Neither a documented command-line tool nor a decompiler.

## Alternatives
Not documented.

## For you
Skip: binary analysis in Haskell, outside the data and MLOps field.
