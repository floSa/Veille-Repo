# duckduckgo/duckduckgo-locales

> duckduckgo.com's **PO translation files**, for translators and the community.

## The problem
Keeping an interface consistent across about a hundred locales is heavy work.

## What it actually does
A `duckduckgo.pot` file lists the source strings, and each locale has its `.po`.
A Node script imports translations from the Smartling service.
Perl tests check format and trademarks.

## How it is wired
```mermaid
flowchart TD
  POT["duckduckgo.pot"] --> FR["fr_FR duckduckgo.po"]
  POT --> DE["de_DE duckduckgo.po"]
  SM["smartling-config.json"] --> AD["adapt-translations-from-smartling.js"]
  AD --> FR
  T2["t/02-format.t"] --> FR
  TR["t/trademark.t"] --> FR
```

## Trying it
For DuckDuckGo employees:
```bash
node ./adapt-translations-from-smartling.js
```

## Cost and gotchas
Free to consult. No declared license, so reuse of the translations is not allowed by default. Major languages go through a professional service.

## What it is not
It is not the search engine's code.
It is not a freely licensed parallel corpus.

## Alternatives
No alternative named in the README.

## For you
Skip it: tempting as a multilingual corpus, but without a license it cannot be used.
