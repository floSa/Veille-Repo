# itchio/itch.io

> **Public documentation and issue tracker of the itch.io game platform.**

## The problem
Creators and buyers need a reference and a place to report bugs.

## What it actually does
The Markdown files in `docs/` make up the itch.io/docs pages.
They cover creators, the API, purchases, accounts and legal notices.
The repository serves as a public issue tracker.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> DR["docs/README.md"]
  CT["CONTRIBUTING.md"] --> RD
  DR --> CR["docs/creators"]
  DR --> AP["docs/api"]
  DR --> GE["docs/general"]
  DR --> LG["docs/legal"]
```

## Trying it
No command documented.

## Cost and gotchas
Last push in May 2024 and 808 open issues.
No licence declared: reuse of the text is not permitted by default.

## What it is not
Not the platform's source code.
The README contains only a title.

## Alternatives
No alternative repository named in the README.

## For you
Skip: documentation for a game store, nothing to draw from it for data or AI.
