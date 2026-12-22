# insightsengineering/cards

> **Former address of a project moved to pharmaverse/cards, with no code.**

## The problem
Old links have to lead to the new repository.

## What it actually does
Announces the move. The repository contains only the README and two `index.html` pages, one of them under `latest-tag/`.

## How it is wired
```mermaid
flowchart TD
  V["Visiteur"] --> R["README.md"]
  V --> I["index.html"]
  V --> L["latest-tag/"]
  L --> LI["latest-tag/index.html"]
  R --> N["pharmaverse/cards"]
```

## Trying it
No command documented.

## Cost and gotchas
No cost. Update references to the new repository.

## What it is not
Not the cards project itself: nothing to install or evaluate here.

## Alternatives
- pharmaverse/cards: this is the project's new address.

## For you
Skip here, because all the content has moved to pharmaverse/cards, the only repository to evaluate.
