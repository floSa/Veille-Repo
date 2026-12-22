# omacom/omarchy-site

> **Website** of the Omarchy Linux system, for those who edit its pages or submit themes.

## The problem
A multilingual site with a manual, news and community themes has to build and verify itself automatically.

## What it actually does
Generates a static Astro site from HTML and Markdown content.
Checks URL parity between versions.
Produces social cards in 51 languages and 22 themes.
Then has a model translate the missing texts in CI.

## How it is wired
```mermaid
flowchart TD
  CON["content/"] --> BIN["bin/build-news"]
  MAN["manual/"] --> BIN
  BIN --> DAT["src/data"]
  DAT --> COMP["src/components"]
  I18N["src/i18n"] --> COMP
  COMP --> AST["astro.config.mjs"]
  AST --> WR["wrangler.jsonc"]
```

## Trying it
```bash
npm ci
npm run dev
npm run build
npm test
```

## Cost and gotchas
Node 24 and Python 3.13 required. No license declared.
A theme submission without a screenshot is not merged.

## What it is not
Not the Omarchy system itself.
Plugins are listed in another repository.

## Alternatives
- omacom/omarchy: the system itself, if it is the distribution that interests you.

## For you
Skip: code of a showcase site; only the automatic translation pipeline is worth a look.
