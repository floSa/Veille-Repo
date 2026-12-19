# JetBrains/kotlin

> Repository of the Kotlin language compiler and tooling, for those who contribute to the language itself.

## The problem
A cross-platform language needs a compiler and analysis chain shared across JVM, JS, Wasm and native.

## What it actually does
Contains the Kotlin compiler, the FIR analysis used by IDEs, incremental compilation and the standard library. The README mostly describes how to build the repository with Gradle, check dependencies and publish artifacts, not how to use Kotlin.

## How it is wired
```mermaid
flowchart TD
  CLI["CLI pipeline"] --> JVM["JVM frontend"]
  CLI --> JS["JS frontend"]
  CLI --> MD["Metadata frontend"]
  JVM --> F2I["FIR to IR"]
  F2I --> WASM["Wasm output"]
  INC["Lookup storage : LookupStorage.kt"] --> CLI
```

## Trying it
```bash
./gradlew
./gradlew dist
./gradlew coreLibsTest
```

## Cost and gotchas
Gradle downloads large dependencies (`intellij-core`, `idea-full`) and provisions Eclipse Adoptium JDKs. The license is not declared in the catalog (the README does not cite it).

## What it is not
Not a tool to install to write Kotlin: it is the compiler's source code. The usage guide is on the Kotlin website.

## Alternatives
No alternative named in the README.

## For you
Ignore this repository: unless you contribute to the compiler, you use Kotlin through its distributions, not by compiling it.
