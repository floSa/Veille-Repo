# accretional/statue

> **Markdown static site generator built on SvelteKit, for blogs and documentation.**

## The problem
Setting up a content site with search requires assembling several tools.

## What it actually does
The `.md` files in `content/` become pages.
Built-in full-text search (Pagefind), themes, components and several templates.
The result is deployed from `build/` to a static host.

## How it is wired
```mermaid
flowchart TD
  M["Markdown content"] --> C["content-processor.js"]
  R["routes du gabarit"] --> C
  R --> CFG["site.config.json"]
  R --> CO["components"]
  CO --> S["Search.svelte"]
  R --> OUT["site statique"]
```

## Trying it
```bash
npm i && npm run build && npm run preview
```
The project initialisation command does not appear in the excerpt provided.

## Cost and gotchas
Free (MIT). Node required; free static hosting is enough.

## What it is not
Not a CMS with an admin interface, despite the internal name "CMS".
No documented server-side dynamic rendering.

## Alternatives
None named in the README.

## For you
Skip unless you want a documentation site in Svelte: nothing data-specific.
