# github/opensource.guide

> **Practical guides** for starting, running and joining an open source project.

## The problem
New maintainers lack guidance on community, governance and contributions.

## What it actually does
Translated Markdown articles gather practices illustrated with examples and quotes.
The static site is built with Jekyll and tested in continuous integration.
The content is under CC-BY-4.0.

## How it is wired
```mermaid
flowchart TD
  ART["_articles/"] --> JK["Jekyll"]
  LOC["_data/locales/"] --> JK
  LAY["_layouts/"] --> JK
  CI["jekyll.yml"] --> BLD["script/build"]
  BLD --> JK
  JK --> PAGES["Site statique"]
```

## Trying it
No documented command in the README: read it at https://opensource.guide/.

## Cost and gotchas
Free. The authors state they are not lawyers.

## What it is not
Not legal advice on licenses.
Not a tool, only reading material.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: consult it the day you publish or maintain an open data tool.
