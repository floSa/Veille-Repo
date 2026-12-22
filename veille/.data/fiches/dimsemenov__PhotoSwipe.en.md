# dimsemenov/PhotoSwipe

> **JavaScript library** for image galleries and full-screen viewing, for web developers.

## The problem
Displaying images full screen with zoom and touch gestures is tedious to code yourself.

## What it actually does
It provides a core (`photoswipe.js`) and a lightbox layer, with their CSS.
Documentation and demos live in `docs/` and `demo-docs-website/`.
The author is preparing a version 6 and asks for feedback.

## How it is wired
Simplified diagram based on the described file tree.
```mermaid
flowchart TD
  P["package.json"] --> J["src/js"]
  P --> C["photoswipe.css"]
  J --> K["keyboard.js, opener.js"]
  J --> D["dist/"]
  M["docs/"] --> W["demo-docs-website/"]
  J --> W
```

## Trying it
```bash
npm run build
npm run watch
```

## Cost and gotchas
Free under MIT. The README is very short: installation is left to the external documentation.
An announced v6 could change the API.

## What it is not
Not a photo manager or host.
The v4 documentation does not apply to v5.

## Alternatives
not documented

## For you
Skip it: a web interface component, to bring out only if a data app has to show an image gallery.
