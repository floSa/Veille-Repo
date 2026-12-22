# refact0r/system24

> **Discord theme** with a terminal look, customizable, for people who use CSS themes.

## The problem
Discord's standard appearance does not suit those who prefer a text style.

## What it actually does
Provides a CSS stylesheet importable by link, with predefined variants (flavors).
Customization goes through variables to copy into QuickCSS.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.css"] --> BLD["scripts/build.js"]
  COL["src/colors.css"] --> BLD
  ASC["src/ascii.css"] --> BLD
  CHK["check-classes.js"] --> MAIN
  BLD --> TH["system24.theme.css"]
  TH --> FL["theme/flavors"]
```

## Trying it
No command documented: add `https://refact0r.github.io/system24/build/system24.css` to the theme links.

## Cost and gotchas
Free, MIT. Assumes a Discord client able to load custom themes, which the README does not detail.

## What it is not
Not an application nor a functional plugin: only styling.
A Discord update may break CSS selectors.

## Alternatives
No alternative named; the theme is inspired by spicetify's text theme.

## For you
Skip it: purely cosmetic, unrelated to data or MLOps.
