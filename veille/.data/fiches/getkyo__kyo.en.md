# getkyo/kyo

> **Scala 3 toolkit with algebraic effects for writing safe, concurrent applications.**

## The problem
In classic Scala, nothing forces you to handle an error, close a resource or await a concurrent task.

## What it actually does
The `A < S` type lists the effects a computation needs, and the compiler refuses to run it until they are handled.
Modules cover concurrency, HTTP, SQL (PostgreSQL, MySQL, SQLite, Dolt), schemas and durable flows.
The same code targets the JVM, JavaScript, Scala Native and WebAssembly.

## How it is wired
```mermaid
flowchart TD
  CORE["kyo-core"] --> DATA["kyo-data"]
  NET["kyo-net"] --> CORE
  HTTP["kyo-http"] --> NET
  SQL["kyo-sql"] --> NET
  MCP["kyo-mcp"] --> HTTP
  TEST["kyo-test"] --> CORE
```

## Trying it
No shell command documented in the excerpt. Dependency to add to `build.sbt`:
```bash
# "io.getkyo" %% "kyo-core" % "<version>"
```

## Cost and gotchas
Free. You need a JDK 21 or later and strict compiler options. IntelliJ poorly follows recent Scala 3 features: a Metals-based IDE is advised.

## What it is not
It is not a lightweight layer: the effect model has to be learned. WebAssembly remains experimental and no artifact is published for it.

## Alternatives
- ZIO: established effect ecosystem, with a migration table provided.
- Cats Effect: another common approach, also covered by the migration.

## For you
Skip it, because a data profile mostly works in Python and this is only useful on an existing Scala codebase.
