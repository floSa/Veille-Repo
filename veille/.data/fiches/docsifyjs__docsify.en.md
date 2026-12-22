# docsifyjs/docsify

> Documentation site **generator** that converts Markdown directly in the browser.

## The problem
Publishing a few pages of documentation often requires a build chain and generated files.

## What it actually does
A router reads the address, loads the Markdown file and converts it to HTML client-side.
No static HTML file is produced.
Full-text search through a plugin, several themes, emojis and a plugin API.
A static server or GitHub Pages is enough.

## How it is wired
```mermaid
flowchart TD
  I["index.js"] --> D["Docsify.js"]
  D --> R["router"]
  R --> F["fetch/index.js"]
  F --> C["compiler.js"]
  D --> P["plugins"]
  C --> T["themes"]
```

## Trying it
No command documented in the README: it refers to the ready-made template, the tutorial and Docsify CLI.

## Cost and gotchas
Free, MIT. Rendering depends on JavaScript on the reader's side.

## What it is not
Not a static generator: search engine indexing and reading without JavaScript suffer.
Not a tool for API documentation extracted from code.

## Alternatives
None named in the README.

## For you
A quick solution to publish the documentation of a small data project on GitHub Pages without a build.
