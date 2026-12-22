# beercss/beercss

> **CSS framework** for Material Design 3 in semantic HTML, with no build step.

## The problem
Material libraries are heavy and often impose tooling.
For a small interface, that is disproportionate.

## What it actually does
Three layers: settings, elements and helpers, assembled by `src/cdn/beer.ts`.
A bit of TypeScript handles dialogs and menus.
Usable via CDN or npm, in standard, scoped and custom-element variants.

## How it is wired
```mermaid
flowchart TD
  S["settings"] --> B["beer.ts"]
  E["elements"] --> B
  H["helpers"] --> B
  B --> I["index.js"]
  B --> SC["scoped/index.js"]
  B --> CE["custom-element/index.js"]
```

## Trying it
```bash
npm i beercss
npm i material-dynamic-colors
```

## Cost and gotchas
Free; the JavaScript is optional but sometimes necessary.
The short-class approach has writing rules to follow.

## What it is not
It is not a library of stateful JavaScript components.
The README acknowledges that its approach does not avoid certain bad practices.

## Alternatives
None named in the README.

## For you
Watch it, for quickly styling a demo page or a small dashboard without a build chain.
