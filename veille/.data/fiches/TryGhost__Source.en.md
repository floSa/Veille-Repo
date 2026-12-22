# TryGhost/Source

> **Default theme** of the Ghost CMS, in Handlebars templates, for site publishers.

## The problem
A Ghost site needs a readable and customisable theme.

## What it actually does
`default.hbs` carries the header and footer; the other templates render home, lists, posts, tags and authors.
Gulp and PostCSS compile the styles and package a zip to upload.
Templates named by slug allow custom pages.

## How it is wired
```mermaid
flowchart TD
  PJ["package.json"] --> GU["gulpfile.js"]
  DF["default.hbs"] --> HM["home.hbs"]
  DF --> PO["post.hbs"]
  DF --> IX["index.hbs"]
  IX --> PC["partials/post-card.hbs"]
  LE["locales/en.json"] --> DF
```

## Trying it
```bash
pnpm install
pnpm dev
pnpm zip
```

## Cost and gotchas
Free, MIT. You need Node, pnpm and a Ghost instance to use it.

## What it is not
It is not Ghost itself nor a static site generator.
This repository tracks development; stable versions are in the releases.

## Alternatives
No alternative named in the README.

## For you
Skip unless you blog on Ghost: it is a web theme, not a data or AI tool.
