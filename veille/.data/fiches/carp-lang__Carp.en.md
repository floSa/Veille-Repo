# carp-lang/Carp

> **Statically typed Lisp language**, without a garbage collector, compiled to C for games and audio.

## The problem
Dynamic or garbage-collected Lisps are ill-suited to real time.
C offers performance but little interactive comfort.

## What it actually does
Manages memory deterministically through ownership tracking, with inferred types.
Offers Lisp macros, compile-time scripting and a REPL.
The compiler, written in Haskell, emits C and interfaces easily with existing C code.

## How it is wired
```mermaid
flowchart TD
  R["src/Repl.hs"] --> P["src/Parsing.hs"]
  P --> X["src/Expand.hs"]
  X --> E["src/Eval.hs"]
  E --> I["src/Infer.hs"]
  I --> M["src/Memory.hs"]
  M --> C["src/Emit.hs"]
  C --> H["core/core.h"]
```

## Trying it
No command documented in the README; see the compiler manual.

## Cost and gotchas
Free, Apache-2.0. The compiler is written in Haskell and the output goes through a C compiler.

## What it is not
Research project: the authors advise against any significant use.
The documentation may be outdated without warning.

## Alternatives
Not documented in the README.

## For you
Skip for production, per the authors' explicit warning; interesting only out of curiosity about language design.
