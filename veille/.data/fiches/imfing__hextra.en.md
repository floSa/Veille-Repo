# imfing/hextra

> Hugo theme for documentation sites and blogs, with search and dark mode.

## The problem
Setting up a clean documentation site takes work on layout and search.
Node-based generators weigh down the toolchain.

## What it actually does
Tailwind-based theme: responsive layout, offline search with FlexSearch, LaTeX, diagrams, shortcodes.
Handles multilingual content and SEO tags.
Requires neither writing JavaScript nor Node to use it.

## How it is wired
```mermaid
flowchart TD
  HU["hugo.toml"] --> BO["layouts/baseof.html"]
  BO --> DOC["layouts/docs/single.html"]
  BO --> BL["layouts/blog/list.html"]
  DOC --> SC["_shortcodes/cards.html"]
  FR["i18n/fr.yaml"] --> PA["_partials/navbar.html"]
  CT["docs/content"] --> DOC
```

## Trying it
No command documented: use the "Use this template" button of the Hextra Starter Template repository.

## Cost and gotchas
Hugo must be installed (single binary). The template provides a GitHub Pages workflow.

## What it is not
Not an API documentation generator from code.
It is only a theme: Hugo is still required.

## Alternatives
- Nextra: cited source of inspiration, to prefer if you are already on Next.js.

## For you
Worth watching: a good choice if you need to publish an ML project's documentation without a Node toolchain.
