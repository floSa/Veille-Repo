# scalameta/mdoc

> **Markdown documentation with compiler-checked Scala blocks, for Scala developers.**

## The problem
The code examples in documentation stop compiling without anyone noticing.

## What it actually does
Compiles and runs the Scala blocks of a markdown document. Available as a command line tool and an sbt plugin, with Scala.js support and an LSP server. Inspired by tut.

## How it is wired
```mermaid
flowchart TD
  CL["cli/src"] --> MD["mdoc/src"]
  SB["mdoc-sbt/src"] --> MD
  LS["mdoc-lsp/src"] --> MD
  PA["parser/shared"] --> MD
  MD --> RN["runtime/src"]
  MJ["mdoc-js/src"] --> MD
```

## Trying it
No command documented in the README; see https://scalameta.org/mdoc.

## Cost and gotchas
Free. JDK 11 or later for the latest version; JDK 8 up to v2.6.1.

## What it is not
It is not a full site generator. It only concerns Scala.

## Alternatives
No comparison in the README, which only cites tut as a source of inspiration.

## For you
Skip unless you document Scala (Spark libraries for instance); there, it prevents stale examples.
