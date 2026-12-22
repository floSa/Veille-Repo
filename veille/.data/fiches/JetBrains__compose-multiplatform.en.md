# JetBrains/compose-multiplatform

> **A declarative UI framework** in Kotlin shared across iOS, Android, desktop and web.

## The problem
Writing the same interface for each platform multiplies code and discrepancies.

## What it actually does
Carries the Jetpack Compose API over to iOS, Android, desktop (JVM) and web, with access to native APIs. A Gradle plugin configures, generates resources and packages desktop and web applications.

## How it is wired
```mermaid
flowchart TD
  GP["gradle-plugins/compose"] --> RES["Génération de ressources"]
  GP --> DP["Empaquetage bureau"]
  GP --> WB["Empaquetage web"]
  RES --> RL["components/resources"]
  CO["components"] --> RL
  HC["html/core"] --> WB
  EX["examples"] --> RL
```

## Trying it
No documented commands in the README, which points to per-platform getting started guides.

## Cost and gotchas
Free under Apache-2.0. Requires the Kotlin and Gradle toolchain, and the native tools for each target. Web is in beta.

## What it is not
It is not a way to write interfaces in Python. Compose HTML is not multiplatform: Kotlin/JS only.

## Alternatives
Not documented.

## For you
Skip it, since this Kotlin mobile UI ecosystem does not serve data or AI work.
