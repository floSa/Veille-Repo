# w3c/wcag

> **Sources of the WCAG 2 web accessibility rules**, with their explanations and techniques.

## The problem
Making an interface accessible requires precise, verifiable criteria, plus examples for applying them.

## What it actually does
Contains one HTML fragment per success criterion and per definition, assembled into the main document. The "Understanding" pages and the techniques are generated with Eleventy and Liquid. Spell checking with cspell.

## How it is wired
```mermaid
flowchart TD
  SC["guidelines/sc"] --> GL["guidelines/index.html"]
  T["guidelines/terms"] --> GL
  U["understanding/"] --> CFG["eleventy.config.ts"]
  TQ["techniques/"] --> U
  CFG --> L["11ty/CustomLiquid.ts"]
  L --> INC["_includes/"]
```

## Trying it
```bash
git clone https://github.com/w3c/wcag.git
npm i
npm run cspell
```
Previewing is described in the build README.

## Cost and gotchas
Free; Node.js required for the build. To consult the rules, the official W3C publication is enough. The drafts in the repository are not the published standard.

## What it is not
Not an automated accessibility testing tool. Nor is it WCAG 3: the repository covers the 2 series.

## Alternatives
No alternative named in the README.

## For you
Watch as a reference: useful when you deliver a dashboard or a demo interface to users, with nothing to install.
