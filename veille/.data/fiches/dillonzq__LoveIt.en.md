# dillonzq/LoveIt

> Blog theme for Hugo with dark mode, search, comments and mathematical formulas.

## The problem
A bare Hugo site requires writing templates, search and layout. That is long for a simple technical blog.

## What it actually does
It provides a responsive layout, Lunr.js or Algolia search and several comment systems. Shortcodes display KaTeX, mermaid, ECharts, maps and audio players. It is multilingual, French included, and handles several analytics tools.

## How it is wired
```mermaid
flowchart TD
  H["hugo.toml"] --> B["baseof.html"]
  B --> HM["home.html"]
  B --> S["single.html"]
  S --> SH["_shortcodes/mermaid.html"]
  E["exampleSite/content/posts"] --> S
```

## Trying it
```bash
hugo server --source=exampleSite
```

## Cost and gotchas
Free. Respect the Hugo version: 0.3.X targets 0.128 to 0.145, `master` is unstable and requires 0.146.

## What it is not
It is not a site generator, Hugo does the generating. Comments and analytics depend on external services.

## Alternatives
- LeaveIt: original theme.
- KeepIt: neighbouring variant, to compare according to the desired style.

## For you
Skip it unless you start a Hugo technical blog, where KaTeX and mermaid would be useful.
