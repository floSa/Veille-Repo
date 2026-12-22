# jerryc127/hexo-theme-butterfly

> **Card-based theme for Hexo blogs, with search, comments, dark mode and statistics.**

## The problem
A static blog's default theme lacks search, a table of contents and comments, which have to be wired up one by one.

## What it actually does
Provides Pug templates and Stylus styles: two-column layout, table of contents, Mathjax or Katex formulas, Mermaid diagrams, Algolia or local search, several comment and audience analytics systems.

## How it is wired
```mermaid
flowchart TD
  cfg["_config.yml"] --> init["scripts/events/init.js"]
  init --> helpers["scripts/helpers"]
  helpers --> idx["layout/index.pug"]
  tags["scripts/tag"] --> idx
  idx --> inc["layout/includes"]
  inc --> css["source/css"]
  inc --> js["source/js/main.js"]
```

## Trying it
```bash
git clone -b master https://github.com/jerryc127/hexo-theme-butterfly.git themes/butterfly
npm install hexo-renderer-pug hexo-renderer-stylus --save
```

## Cost and gotchas
Free. npm installation requires Hexo 5.0.0 or later. The optional services (Algolia, chat, advertising, analytics) have their own accounts and terms.

## What it is not
Not a site generator: you need Hexo. The profusion of options makes configuration heavy.

## Alternatives
- hexo-theme-melody: theme this one is derived from.

## For you
Skip unless you already run a Hexo blog: nothing for data or AI.
