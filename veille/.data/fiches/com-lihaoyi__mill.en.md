# com-lihaoyi/mill

> Build tool for Java, Scala and Kotlin, simpler than Maven and Gradle, for JVM developers.

## The problem
JVM builds are slow, verbose and confusing with Maven or Gradle.

## What it actually does
Declarative `build.mill.yaml` files; the README claims builds 3 to 7 times faster than Maven or Gradle thanks to caching and parallelism. A persistent daemon resolves and runs tasks. Modules for Java, Scala and Kotlin, IDE integration through BSP.

## How it is wired
```mermaid
flowchart TD
  S["mill / mill.bat"] --> D["runner/daemon"]
  D --> R["core/resolve"]
  R --> E["core/exec"]
  E --> A["core/api"]
  J["libs/javalib"] --> A
  L["libs/scalalib, libs/kotlinlib"] --> J
```

## Trying it
```bash
./mill compile
./mill run --text hello
./mill test
```

## Cost and gotchas
Free, MIT. A JDK is required, not detailed in the README. Several maintenance branches run in parallel: check the targeted version (stable 1.4.1).

## What it is not
Not a Python or data tool. The "3 to 7 times faster" figure is the author's own comparison.

## Alternatives
Maven and Gradle: the README cites them to compare itself; they have a larger ecosystem.

## For you
Ignore: a JVM build tool, useful only if you build Scala or Java projects (Spark, for example).
