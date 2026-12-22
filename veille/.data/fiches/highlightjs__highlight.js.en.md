# highlightjs/highlight.js

> **JavaScript syntax highlighter** for browser and server, with automatic language detection.

## The problem
Code displayed without highlighting reads poorly in documentation or an interface.
Annotating each block by hand is tedious.

## What it actually does
It highlights `pre code` blocks with one grammar per language and guesses the language if the class is missing.
It can be used from a CDN, an npm package, Node (CommonJS or ES6) or a Web Worker.
You can register only the languages you need to slim the bundle.

## How it is wired
```mermaid
flowchart TD
  L["src/languages/"] --> H["src/highlight.js"]
  Lib["src/lib/"] --> H
  H --> B["tools/build.js"]
  S["src/styles/"] --> B
  B --> Br["build_browser.js"]
  B --> C["build_cdn.js"]
  T["test/markup et detect"] --> H
```

## Trying it
```bash
npm install highlight.js
node tools/build.js -t node
```

## Cost and gotchas
Free, with no framework dependency. The CDN package does not contain all languages.
Version 11 brought breaking changes. Do not link directly to the GitHub source code.

## What it is not
Not a code editor nor a full parser.
Automatic detection can be wrong: specify the language class.

## Alternatives
not documented

## For you
Adopt for any web app or report displaying code or queries: short integration and selective imports.
