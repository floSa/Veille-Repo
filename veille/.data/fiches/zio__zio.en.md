# zio/zio

> **Scala library** for asynchronous and concurrent programming with fibers, for JVM developers.

## The problem
Writing concurrent code without resource leaks, deadlocks or lost errors is hard with classic primitives.

## What it actually does
Provides typed effects executed by non-blocking fibers, with no external dependency.
Manages resources, errors and service injection via `ZLayer`.
Offers streams (`ZStream`), software transactional memory (STM) and primitives (`Queue`, `Ref`, `Semaphore`).
Enables deterministic tests with test services.

## How it is wired
```mermaid
flowchart TD
  USER["User Code"] --> ZIO["ZIO.scala"]
  SVC["Service Definitions"] --> ZL["ZLayer.scala"]
  ZIO --> RT["Runtime.scala"]
  RT --> FIB["Fiber.scala"]
  FIB --> SC["Scope.scala"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. You need to know Scala and the JVM, and the functional model takes time to learn.

## What it is not
Not a web framework or a distributed processing engine.
The list of companies in the README is not a measure of quality.

## Alternatives
No alternative named in the README.

## For you
Skip it: relevant only if your stack is in Scala; a Python data profile gets nothing from it.
