# mdn/translated-content

> **Translations** of the MDN web documentation, for contributors and reviewers by language.

## The problem
The web's reference documentation being in English holds back some developers.

## What it actually does
Hosts the translated pages under `files/`, one tree per language.
Only accepts updates for languages with an active team: fr, ja, ko, pt-BR, ru, zh, es.
Scripts and a lint check documents before review.

## How it is wired
```mermaid
flowchart TD
  C["CONTRIBUTING.md"] --> FR["files/fr"]
  FR --> L["lint markdown"]
  ZH["files/zh-cn"] --> D["check-document-locale.js"]
  RU["files/ru"] --> U["check-url-locale.js"]
  L --> P["PEERS_GUIDELINES.md"]
  D --> P
```

## Trying it
No documented command. Read `CONTRIBUTING.md` then pick an `l10n-fr` ticket.

## Cost and gotchas
Free. Translated pages may lag behind the English original.

## What it is not
Neither the English content nor the MDN site engine.

## Alternatives
None named in the README.

## For you
Skip it: you consult MDN on the site; this repository is only for contributing to translations.
