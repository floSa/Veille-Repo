# CodenameCrew/codename-website

> **Website, wiki and API documentation** of the Codename Engine modding engine, for its contributors.

## The problem
A modding engine needs a wiki, an API reference and tools accessible to modders.
Without a dedicated repository, this content stays scattered and hard to fix.

## What it actually does
Uses build.js to assemble pages, a Markdown wiki (wiki/wiki.json), featured mods and tools.
api-generator produces the Haxe API documentation, filtered by filter.py.
The compiled result lands in the export folder, served locally on port 4030.

## How it is wired
```mermaid
flowchart TD
  WIKI["wiki et wiki.json"] --> PAGES["src/pages"]
  FEAT["featured-mods"] --> PAGES
  BJS["src/build.js"] --> PAGES
  TOOLS["tools"] --> BJS
  GEN["api-generator/src/Main.hx"] --> FLT["api-generator/api/filter.py"]
  FLT --> BJS
```

## Trying it
```bash
npm install
npm run build
./webserver.sh
```

## Cost and gotchas
Node.js required; Python and lxml only to regenerate the API documentation.
Updating the API depends on a .bat script from the main repository.

## What it is not
It is not the Codename Engine itself.
It is not a reusable site generator, and no licence is declared.

## Alternatives
No alternative named in the README.

## For you
Skip: it is the website of a game engine, unrelated to data or AI.
