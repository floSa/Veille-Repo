# GorvGoyl/Clone-Wars

> **Directory of clones** and open source alternatives to well-known sites, for learning.

## The problem
Finding the code of an application that resembles a well-known service means digging through GitHub.

## What it actually does
Two tables: clones with a tutorial, and clones or alternatives with demo, repository and tech stack.
Stars serve as a clue to tell a mock-up from finished software.

## How it is wired
Simplified diagram based on the structure of the list.
```mermaid
flowchart TD
  R["README.md"] --> T["Clones with Tutorials"]
  R --> A["Clones and Alternatives"]
  T --> L["entrée de projet"]
  A --> L
  L --> D["démo"]
  L --> S["dépôt source"]
```

## Trying it
No documented command: browse the tables or the site gourav.io/clone-wars.

## Cost and gotchas
Free. Last push in August 2024 and the author is looking for a maintainer: some links are probably dead.

## What it is not
Not code. Most of the clones are non-functional interface mock-ups.

## Alternatives
- meilisearch: cited as an alternative to Algolia.
- baserow: cited as an alternative to Airtable.

## For you
Skip: an ageing web inspiration list, of little use for data.
