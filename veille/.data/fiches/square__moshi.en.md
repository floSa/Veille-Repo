# square/moshi

> **JSON library for Java, Kotlin and Android**, with composable type adapters.

## The problem
Converting JSON to objects by hand is verbose, and errors are hard to locate.

## What it actually does
Serialises and deserialises classes, `@ToJson` and `@FromJson` adapters, custom names through `@Json`.
Kotlin through reflection or KSP code generation.
Errors give the path of the faulty field. Built on Okio.

## How it is wired
```mermaid
flowchart TD
  ADP["moshi-adapters"] --> CORE["moshi/src"]
  KT["moshi-kotlin"] --> CORE
  GEN["moshi-kotlin-codegen"] --> KT
  TEST["moshi-kotlin-tests"] --> GEN
  EX["examples/src"] --> CORE
```

## Trying it
No shell command documented. Gradle dependencies:
```bash
implementation("com.squareup.moshi:moshi-kotlin:2.0.0-alpha.1")
ksp("com.squareup.moshi:moshi-kotlin-codegen:2.0.0-alpha.1")
```

## Cost and gotchas
Without a no-argument constructor, Java default values are ignored.
Kotlin reflection adds about 2.5 MiB. The versions cited are alphas.

## What it is not
Less configurable than Gson and with no `JsonElement` model.
No date adapter provided out of the box in the core.

## Alternatives
The README cites Gson, from which migration is simple, with no usable repo link.

## For you
Skip: a JVM and Android tool, while Pydantic covers this need on the Python side.
