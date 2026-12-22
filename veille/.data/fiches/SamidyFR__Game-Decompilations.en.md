# SamidyFR/Game-Decompilations

> **Alphabetical list of video game decompilation projects, for the curious and modders.**

## The problem
Decompilation projects are scattered. Finding out whether one exists for a given game means searching everywhere.

## What it actually does
A long README of alphabetically sorted links to external repos.
An `index.html` page presents the same list.
Contributions go through `CONTRIBUTING.md`, and some entries are marked with a warning.

## How it is wired
```mermaid
flowchart TD
  CT["CONTRIBUTING.md"] --> R["README.md - liste"]
  C["CREDITS.md"] --> R
  R --> EXT["Dépôts externes de décompilation"]
  R --> I["index.html"]
  S["style.css"] --> I
```

## Trying it
No command documented: you browse the list with Ctrl+F.

## Cost and gotchas
Free. Some decompilations are unfinished and should be checked before downloading.

## What it is not
It is not a source of games or verified code. The list is in progress, with gaps and duplicates. The legal status of each project is not documented.

## Alternatives
No alternative named in the README.

## For you
Skip, since it is a hobby directory with no use for data, AI or MLOps.
