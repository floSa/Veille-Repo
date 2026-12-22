# mikepenz/AboutLibraries

> **Collects the dependencies and licences** of a Kotlin or Android project and displays them in the application.

## The problem
Maintaining an application's list of libraries and licences by hand is long and quickly wrong.
Compliance depends on it.

## What it actually does
A Gradle plugin generates at build time a JSON of the dependencies and their licences.
Compose modules (Material 2, Material 3, Wear) display it, and `core` lets you read it from code.
A strict mode fails the build on a disallowed licence.
CSV and text exports, and detection of funding options, are provided.

## How it is wired
```mermaid
flowchart TD
  CFG["config/ - libraries, licenses, funding"] --> PLUG["plugin-build/plugin"]
  PLUG --> CORE["aboutlibraries-core"]
  CORE --> COMP["aboutlibraries-compose"]
  COMP --> M2["aboutlibraries-compose-m2"]
  COMP --> M3["aboutlibraries-compose-m3"]
  M3 --> SAMP["sample/"]
```

## Trying it
```bash
./gradlew app:exportLibraries
./gradlew app:findLibraries
./gradlew :sample:desktop:run
```

## Cost and gotchas
You need a Gradle project (JVM, Kotlin). Fetching remote licences requires a GitHub token.
With AGP 9, resource shrinking can remove the JSON without a keep file.

## What it is not
Not a legal audit: compile-only dependencies may appear, and native sub-dependencies are not resolved.
Generation is only automatic with the dedicated Android plugin.

## Alternatives
- cashapp/licensee: the README cites this project as inspiration for licence collection.

## For you
Ignore: a tool specific to the Gradle and Kotlin ecosystem, of no use in a Python data or MLOps pipeline.
