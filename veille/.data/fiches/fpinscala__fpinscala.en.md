# fpinscala/fpinscala

> **Exercises, hints and solutions** for the book Functional Programming in Scala, for its readers.

## The problem
Learning functional programming by reading alone is not enough.

## What it actually does
Provides exercise skeletons per chapter, hints, explained answers and tests.
Two branches, for the first and second editions.
Covers state, parallelism, parsing, monads and I/O streams.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> E["exercises/"]
  T["StateSuite.scala"] --> E
  E --> H["answerkey hint.md"]
  H --> A["answerkey answer.md"]
  A --> S["answers/"]
```

## Trying it
```bash
scala-cli compile .
scala-cli console .
scala-cli test .
```

## Cost and gotchas
Free, MIT; the book is separate. Real requirement: Scala CLI. Tests fail until the exercises are done.

## What it is not
Not a standalone course without the book.
Last push in December 2024.

## Alternatives
not documented in the README.

## For you
Skip it, unless you want to learn Scala for Spark: the content targets functional theory, not data.
