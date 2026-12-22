# freeCodeCamp/devdocs

> **API documentation browser** that brings many docs together in one web interface with instant search.

## The problem
You juggle dozens of documentation sites with different layouts and search tools.

## What it actually does
A Ruby scraper cleans up third-party documentation and produces pages and JSON indexes.
A JavaScript application displays them, with search, offline mode and keyboard shortcuts.
A hosted version exists on devdocs.io.

## How it is wired
```mermaid
flowchart TD
  U["url_scraper.rb"] --> S["scraper.rb"]
  F["file_scraper.rb"] --> S
  S --> M["manifest.rb"]
  S --> D["documentation générée"]
  D --> W["app.rb"]
  W --> C["app.js"]
  C --> Q["searcher.js"]
```

## Trying it
```bash
docker run --name devdocs -d -p 9292:9292 ghcr.io/freecodecamp/devdocs:latest
```

## Cost and gotchas
Free. For manual installation: Ruby 4.0.7, libcurl and bsdtar. Updating goes through `git pull` and re-downloading the docs.

## What it is not
Neither a programming guide nor a full-text engine: only API references are indexed. The team is looking for maintainers.

## Alternatives
No competitor named; the README lists integrations (Emacs, Vim, VS Code).

## For you
Adopt it: the online version is enough to look up Python and common libraries, even offline.
