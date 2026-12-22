# Evavic44/portfolio-ideas

> **Community list** of developer portfolios with screenshots, links and technologies.

## The problem
When it is time to build your portfolio, concrete examples are scarce and you don't know which stack the sites you admire are built with.

## What it actually does
A table lists author, screenshot, address, repository when public, and technologies used. Contributions come in through pull requests. Judging by the file tree, the documentation site is built with VitePress and deployed by GitHub Actions.

## How it is wired
Simplified diagram based on the one provided.
```mermaid
flowchart TD
  C["Contributeur"] --> R["Dépôt GitHub"]
  R --> D["docs/"]
  V["docs/.vitepress"] --> P["package.json"]
  D --> P
  W[".github/workflows"] --> P
  P --> S["Site statique"]
```

## Trying it
No documented command: the README is read directly.

## Cost and gotchas
Free. Some links and screenshots may be outdated; the list depends on contributions.

## What it is not
It is not a template to clone or a portfolio generator. The repository's MIT licence does not necessarily cover the listed sites. Many have no public code.

## Alternatives
None named in the README.

## For you
Inspiration for your portfolio only, geared towards web development and little towards data or ML profiles.
