# NeoApplications/Neo-Store

> **F-Droid client for Android** with many built-in repositories, for users of free applications.

## The problem
Browsing and updating free applications spread across several repositories is slow with a basic client.

## What it actually does
Syncs F-Droid repositories (about a hundred built in), offers extended filters, themes, reproducible build labels, a privacy panel and repository control.

## How it is wired
Simplified diagram based on the diagram.
```mermaid
flowchart TD
  gradle["build.gradle.kts"] --> main["src/main"]
  neo["src/neo"] --> main
  main --> schemas["schemas/ base Room"]
  perm["privapp-permissions-neostore.xml"] --> main
  meta["metadata/"] --> main
  tests["src/test"] --> main
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, GPL-3.0 license. Roadmap hosted on Codeberg.

## What it is not
Not a store that hosts its own applications: it reads third-party repositories, whose reliability you have to judge.

## Alternatives
None named in the README.

## For you
Skip it: a consumer mobile app, unrelated to data or MLOps.
