# GaloisInc/llvm-pretty

> **Haskell library** to build an LLVM AST and write it as assembly, for compiler authors.

## The problem
Producing LLVM assembly by string concatenation is fragile.
A typed representation and a version-aware printer are needed.

## What it actually does
Offers a monadic interface to define and call functions.
Covers almost everything you can do with an LLVM AST.
Does not read bitcode: that part is in llvm-pretty-bc-parser.

## How it is wired
```mermaid
flowchart TD
  EX["examples/Factorial.hs"] --> LLVM["src/Text/LLVM.hs"]
  LLVM --> AST["src/Text/LLVM/AST.hs"]
  CMB["Combine.hs"] --> AST
  AST --> PP["src/Text/LLVM/PP.hs"]
  TRI["Triple/Print.hs"] --> PP
  TM["test/Main.hs"] --> PP
```

## Trying it
No command documented in the README.

## Cost and gotchas
Requires a Haskell environment. Some valid ASTs cannot be read back by llvm-pretty-bc-parser.

## What it is not
It is not an LLVM parser.
It is neither a native binding to the LLVM libraries nor a compiler.

## Alternatives
- GaloisInc/llvm-pretty-bc-parser: complement to use for reading bitcode.

## For you
Skip unless you are writing a compiler in Haskell: no common use in data or MLOps.
