# nunocoracao/blowfish

> **A Hugo theme rich in shortcodes, for anyone publishing a blog or a static site.**

## The problem
Building a readable static site means coding layout, search, dark mode and multilingual support.
Minimalist themes leave these pieces for you to write.

## What it actually does
Hugo templates styled with Tailwind CSS 4, driven by TOML files.
Client-side search with Fuse.js, Mermaid, Chart.js, KaTeX, more than 40 shortcodes.
Views and likes via Firebase, optional.
A skill lets a code agent install and configure the theme.

## How it is wired
```mermaid
flowchart TD
  cfg["config/_default/hugo.toml"] --> lay["layouts/_default/baseof.html"]
  lay --> part["layouts/partials/"]
  lay --> short["layouts/shortcodes/"]
  i18n["i18n/"] --> part
  ex["exampleSite/content/"] --> lay
  plug[".claude-plugin/marketplace.json"] --> ex
```

## Trying it
```bash
npm i -g blowfish-tools
blowfish-tools new mynewsite
```

## Cost and gotchas
Free; you need Hugo, Git and Node.js (or Go for Hugo modules).
Moving from v2 to v3 as a Hugo module requires changing the import path.

## What it is not
It is not a site generator: Hugo does the work.
It is not a CMS, content stays in files.

## Alternatives
No alternative named in the README.

## For you
Watch if you want a technical blog with formulas and diagrams without writing front-end code: KaTeX, Mermaid and charts are already built in.
