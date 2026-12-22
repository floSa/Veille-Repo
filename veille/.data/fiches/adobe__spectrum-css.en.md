# adobe/spectrum-css

> **The CSS implementation of Adobe's Spectrum design system, for front-end developers.**

## The problem
Reproducing a design system by hand yields inconsistent components and themes to rewrite.
Colour and scale values end up scattered.

## What it actually does
Publishes one npm package per component, versioned separately.
Tokens become CSS variables, overridable through `--mod` properties.
Handles contexts, desktop and mobile scales, light and dark via classes.
CSS only: no interactivity beyond what CSS allows.

## How it is wired
```mermaid
flowchart TD
  TOK["tokens/utilities"] --> CUS["tokens/custom"]
  CUS --> COMP["components"]
  ICO["ui-icons"] --> COMP
  PL["plugins/postcss-add-theming-layer"] --> BLD["tasks/component-builder.js"]
  COMP --> BLD
  BLD --> BUN["tools/bundle"]
  COMP --> SB[".storybook"]
```

## Trying it
```bash
yarn add -DW @spectrum-css/tokens @spectrum-css/typography @spectrum-css/page @spectrum-css/icon @spectrum-css/button
```

## Cost and gotchas
Free, but the repository is archived and read-only.
Without the tokens package, you have to define the variables yourself, otherwise many styles are missing.

## What it is not
It is not a library of interactive components.
No more fixes: the README points to Spectrum Web Components.

## Alternatives
- Spectrum Web Components: the stated successor, interactive components built on web components.

## For you
Skip: the project is archived, so there is no point building an internal tool interface on it.
