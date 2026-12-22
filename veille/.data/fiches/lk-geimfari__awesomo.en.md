# lk-geimfari/awesomo

> **Abandoned list of open source projects by language**, declared dead by its author.

## The problem
Finding a project to contribute to in your language takes sorting.

## What it actually does
A README points to one Markdown file per language in `languages/`.
The author announces that the list is no longer updated or open to contributions.

## How it is wired
```mermaid
flowchart TD
  RM["README.md"] --> PY["languages/PYTHON.md"]
  RM --> RS["languages/RUST.md"]
  RM --> GO["languages/GOLANG.md"]
  RM --> CPP["languages/C++.md"]
  CN["CONTRIBUTING.md"] --> RM
```

## Trying it
Nothing to install, no documented command.

## Cost and gotchas
Free, CC0. The links will age with nobody fixing them.

## What it is not
It is no longer a selection of active projects, despite the contribution section still at the bottom.

## Alternatives
No alternative named in the README.

## For you
Skip it: the author calls it dead, it is no longer useful for monitoring.
