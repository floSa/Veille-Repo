# haikuports/haikuports

> **Build recipes to port free software to the Haiku system.**

## The problem
Free software does not build as is on Haiku.
Without shared recipes, everyone redoes the same adaptations.

## What it actually does
The repository arranges packages by Gentoo-style categories.
Each folder contains `.recipe` files that describe source, dependencies and build.
The README points to the wiki for everything else.

## How it is wired
```mermaid
flowchart TD
  FV["FormatVersions - format des recettes"] --> ML["media-libs"]
  FV --> HA["haiku-apps"]
  DL["dev-libs"] --> LG["dev-lang"]
  LG --> DP["dev-python"]
  DQ["dev-qt"] --> KA["kde-apps"]
  KF["kde-frameworks"] --> KA
```

## Trying it
No command documented in the README; read the wiki.

## Cost and gotchas
Free, but only useful with a Haiku system.
The documentation is outside the repository.

## What it is not
Not the Haiku system itself, nor a package manager for Linux.
The repository's MIT license does not describe that of the ported software.

## Alternatives
None named in the README.

## For you
Ignore: no data or AI use unless you develop for Haiku.
