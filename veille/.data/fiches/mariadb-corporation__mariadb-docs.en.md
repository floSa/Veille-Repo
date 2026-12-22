# mariadb-corporation/mariadb-docs

> **Sources of the MariaDB documentation**, published online, for users and contributors.

## The problem
The documentation of several products must stay consistent and fixable.
Without open sources, reporting an error is laborious.

## What it actually does
Organises Markdown files by product: server, MaxScale, ColumnStore, Galera, connectors, cloud.
Each folder has its SUMMARY.md as a table of contents.
Release notes are grouped separately.

## How it is wired
```mermaid
flowchart TD
  REL["release-notes"] --> SERVER["server"]
  GAL["galera-cluster"] --> SERVER
  SERVER --> SUM["SUMMARY.md"]
  MAXS["maxscale"] --> SUM
  CONN["connectors"] --> SUM
  CLOUD["mariadb-cloud"] --> SERVER
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free to read on mariadb.com/docs. No declared license according to the catalogue.

## What it is not
It is not the MariaDB code.
It is not a project to install.

## Alternatives
No alternative named in the README.

## For you
Skip it as a repository: consult the published site if you run MariaDB, the sources add nothing.
