# McShelby/hugo-theme-relearn

> **Hugo theme** for multilingual documentation sites, usable even offline.

## The problem
Putting together readable documentation with search, menus and printing takes a lot of integration work.

## What it actually does
Provides a sidebar menu, search, light and dark modes, printing and version management.
Offers shortcodes for Mermaid, math, OpenAPI and tabs.
Works over `file://` and without third-party services. Derived from the Learn theme.

## How it is wired
```mermaid
flowchart TD
  C["docs/content"] --> D["layouts/_default"]
  D --> P["layouts/partials"]
  D --> S["layouts/shortcodes"]
  S --> P
  P --> I["i18n"]
  H["hugo.yaml"] --> D
```

## Trying it
No command in the README, which points to a getting started guide.

## Cost and gotchas
Free, MIT. Requires Hugo; the minimum version is not stated in the README.

## What it is not
Not a standalone site generator nor an online editable wiki. It does not produce API documentation from code.

## Alternatives
- Learn: the original theme Relearn comes from.

## For you
Watch it: a solid candidate for documenting a data project with Mermaid and formulas, without Python.
