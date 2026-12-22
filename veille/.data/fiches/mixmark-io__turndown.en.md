# mixmark-io/turndown

> **HTML to Markdown converter** in JavaScript, extensible with rules.

## The problem
Raw HTML is verbose and tedious to store, reread or give to a language model.

## What it actually does
Takes an HTML string or a DOM node and returns Markdown, under Node or in the browser.
`filter` and `replacement` rules adapt the conversion, with `keep` and `remove`.
Plugins add formats, for example tables and strikethrough.
Markdown characters in the text are escaped by regular expressions.

## How it is wired
```mermaid
flowchart TD
  td["src/turndown.js"] --> hp["src/html-parser.js"]
  hp --> root["src/root-node.js"]
  root --> ws["src/collapse-whitespace.js"]
  td --> rules["src/rules.js"]
  rules --> cm["src/commonmark-rules.js"]
  rc["config/rollup.config.mjs"] --> td
```

## Trying it
```bash
npm install turndown
npm run build
```

## Cost and gotchas
Free, MIT. Tables require the `turndown-plugin-gfm` plugin.
Escaping can be aggressive; it can be replaced by overriding `TurndownService.prototype.escape`.

## What it is not
Not a content extractor: menus and ads are converted like the rest if you do not remove them.
Not a scraper: it neither downloads nor executes pages.

## Alternatives
None cited in the README.

## For you
Useful in a JavaScript RAG ingestion pipeline to lighten the HTML before chunking; in Python, it is not the right ecosystem.
