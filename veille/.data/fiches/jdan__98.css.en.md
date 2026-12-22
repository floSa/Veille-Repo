# jdan/98.css

> **Stylesheet** that gives semantic HTML the look of Windows 98.

## The problem
Faithfully reproducing an old interface by hand takes dozens of details of borders and fonts.

## What it actually does
A single CSS file styles windows, title bars and components from semantic HTML.
No embedded JavaScript: it works with any framework.
It loads from unpkg, npm or the releases.
A build script compiles `style.css` and generates the documentation site.

## How it is wired
```mermaid
flowchart TD
  fonts["fonts/src ms-sans-serif"] --> style["style.css"]
  style --> build["build.js"]
  pkg["package.json"] --> build
  build --> ejs["docs/index.html.ejs"]
  srv["server.js"] --> ejs
  ejs --> dcss["docs/docs.css"]
```

## Trying it
```bash
npm install 98.css
npm install
npm start
```

## Cost and gotchas
Free, under MIT. The last push dates from September 2025.
The unpkg link without a version number follows the latest publication: better to pin it.

## What it is not
Not an interactive component library: window and tab behavior still has to be written.
Not a modern theme nor guaranteed accessible by default; the README says nothing about it.

## Alternatives
- XP.css: same principle for the Windows XP look.
- 7.css: same principle for Windows 7.

## For you
Skip: aesthetic gadget, at best for dressing up a demo, with no connection to data or AI.
