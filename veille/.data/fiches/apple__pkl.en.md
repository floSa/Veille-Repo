# apple/pkl

> Validated, tooled configuration language, with a CLI and code generators, for infrastructure teams.

## The problem
Configurations in YAML or JSON have neither validation nor reuse. Errors show up at deployment.

## What it actually does
Pkl is a configuration language with built-in validation. From the architecture, a central engine (pkl-core: parser, evaluator, module resolution) is used by a CLI, a Gradle plugin, a server and an executor. Generators produce Java and Kotlin code, and a module generates documentation. A standard library covers JSON, YAML and XML.

## How it is wired
```mermaid
flowchart TD
  A["Utilisateur"] --> B["pkl-cli"]
  A --> C["pkl-gradle"]
  B --> D["pkl-core"]
  C --> D
  D --> E["stdlib"]
  D --> F["pkl-codegen-java / kotlin"]
  D --> G["pkl-doc"]
```

## Trying it
```bash
# Aucune commande dans le README : l'installation et la référence du langage
# sont sur pkl-lang.org (liens « Installation » et « Language Reference »).
```

## Cost and gotchas
Free. The project is a multi-module Gradle build, so compiling from source requires a JVM toolchain. CI artifacts are on a Sonatype repository.

## What it is not
Not a deployment tool: it produces configuration, it does not apply it. Integrations (Go, Swift, Kubernetes, editors) live in other apple/pkl-* repositories.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: interesting for structuring pipeline or ML deployment configs, but nothing AI in itself; worth testing if YAML makes you suffer.
