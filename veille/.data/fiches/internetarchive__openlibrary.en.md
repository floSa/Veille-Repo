# internetarchive/openlibrary

> **The Internet Archive's book catalogue**, a complete, self-hostable web application.

## The problem
Cataloguing millions of books requires record import, deduplication, search and collaborative editing.

## What it actually does
Application on the Infogami framework, with plugins and templates in `openlibrary/`.
Record import (including MARC) and validation through `openlibrary/catalog`.
Search through Solr; batch processing in `scripts/`.
The repository documentation is a knowledge base in Markdown, also written for AI agents.

## How it is wired
```mermaid
flowchart TD
  CMP["compose.yaml"] --> APP["openlibrary/app.py"]
  APP --> INF["infogami"]
  PLG["openlibrary/plugins"] --> APP
  CAT["openlibrary/catalog"] --> PLG
  SOLR["conf/solr"] --> PLG
  SCR["scripts"] --> CAT
  TPL["openlibrary/templates"] --> PLG
```

## Trying it
No command in the README provided: installation is described in `ai-coding-guide.md`.

## Cost and gotchas
Free, under AGPL-3.0: a modified service exposed online must publish its code. Heavy stack to launch (Docker Compose, database, Solr).

## What it is not
It is not turnkey personal library software.
The text provided is the index of the knowledge base, not a user guide.

## Alternatives
None named in the README.

## For you
Worth watching for the knowledge base verified against the code, a reusable model of documentation aimed at agents.
