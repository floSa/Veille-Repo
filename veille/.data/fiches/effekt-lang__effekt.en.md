# effekt-lang/effekt

> **Research language** with effects and handlers, with a compiler written in Scala.

## The problem
Languages with effect handlers often require heavy concepts to express effects.

## What it actually does
Offers an effect language that aims for lighter concepts, with several runtimes (JavaScript, LLVM, Chez).
Case studies and a language tour serve as documentation.

## How it is wired
```mermaid
flowchart TD
  sbt["build.sbt"] --> shared["effekt/shared"]
  shared --> jvm["effekt/jvm"]
  shared --> js["effekt/js"]
  shared --> common["libraries/common"]
  common --> llvm["libraries/llvm"]
  pos["examples/pos"] --> shared
```

## Trying it
No command documented in the README; installation is described on the project site.

## Cost and gotchas
Free. The compiler is in Scala, so plan for a JVM.

## What it is not
Not an established language for production.
The README details neither installation nor libraries.

## Alternatives
- None named in the README.

## For you
Skip it: a programming language theory topic, with no ecosystem useful to data or AI work.
