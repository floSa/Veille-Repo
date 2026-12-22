# bazelbuild/bazel

> **Multi-language build and test system**, for teams with large code repositories.

## The problem
Rebuilding an entire large repository on every change slows continuous integration.

## What it actually does
Analyses the dependencies of the requested targets and rebuilds only what is necessary.
Local and distributed cache, parallel execution.
Handles Java, C++, Go, Android, iOS and extends with rules in Starlark.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> L["main.cc"]
  L --> B["blaze.cc"]
  B --> A["Analyse des dépendances"]
  S["Starlark Eval.java"] --> A
  A --> C["Caches"]
  A --> E["Exécution parallèle"]
```

## Trying it
No command documented in the README, which points to the installation guides and tutorials.

## Cost and gotchas
Free, but a learning curve and build files to write.
A distributed cache is infrastructure to host.

## What it is not
Not a package manager nor a data pipeline scheduler.
Disproportionate for a small repository.

## Alternatives
No alternative named in the README.

## For you
Worth watching: interesting for a multi-language ML monorepo, too heavy otherwise.
