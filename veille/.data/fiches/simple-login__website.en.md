# simple-login/website

> **Hugo showcase site** for the SimpleLogin email alias service.

## The problem
Presenting the product, its FAQ, pricing and blog in about twenty languages.

## What it actually does
Hugo static site: content in `content`, FAQ and pricing in `data`, translations in `i18n`, templates in `layouts`, deployment via Netlify.

## How it is wired
```mermaid
flowchart TD
  CFG["config.yaml"] --> IDX["layouts/index.html"]
  DATA["data/faq"] --> IDX
  I18N["i18n/en.yaml"] --> HEAD["partials/header.html"]
  BLOG["content/blog"] --> SINGLE["blog/single.html"]
  CFG --> NET["netlify.toml"]
```

## Trying it
```bash
hugo server
```
Hugo v0.92.1 required; local site on port 1313.

## Cost and gotchas
Free. An old Hugo version is imposed and no license is declared.

## What it is not
It is not the code of the alias service or of the identity provider.

## Alternatives
No alternative named in the README.

## For you
Skip: a marketing page; for aliases, it is the product you should evaluate, not this repository.
