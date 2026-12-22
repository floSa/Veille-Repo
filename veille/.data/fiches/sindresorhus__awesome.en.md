# sindresorhus/awesome

> **Directory of hand-picked topic lists**, for anyone exploring a technical field.

## The problem
Discovering the good tools of an unfamiliar field takes time, and search engines mix quality with noise.

## What it actually does
A README sorted by broad themes: platforms, languages, front-end, back-end, computer science, big data, databases, security.
Each entry points to another external "awesome" list.
Side documents explain how to contribute and create your own list.

## How it is wired
```mermaid
flowchart TD
  reader(("Reader")) -->|parcourt| contents["readme.md : Contents"]
  contents --> resources["Curated resources"]
  resources --> external["Linked resources"]
  contents --> contrib["contributing.md"]
  contents --> create["create-list.md"]
  contents --> definition["awesome.md"]
```

## Trying it
No documented command: browse it in the README or via awesome.re.

## Cost and gotchas
Free, content under CC0. Depth and maintenance depend on each linked list, managed separately.

## What it is not
It is not a comparison: no measurements or ratings. A list being present does not guarantee its links are up to date.

## Alternatives
No alternative repo named in the README.

## For you
An entry point for the Data Engineering, Deep Learning or Generative AI sections when you tackle a new subject, not a feed to follow daily.
