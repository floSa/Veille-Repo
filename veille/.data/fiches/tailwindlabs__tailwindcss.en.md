# tailwindlabs/tailwindcss

> **Utility CSS framework** to compose custom interfaces directly in the markup.

## The problem
Hand-written stylesheets grow and are hard to maintain.

## What it actually does
According to the code: it scans project files, extracts the classes used and generates the corresponding CSS.
Adapters cover Vite, PostCSS, Webpack and Turbopack, and a separate CLI migrates old versions.
The README is one sentence long.

## How it is wired
```mermaid
flowchart TD
  cli["CLI index.ts"] --> scanner["scanner/mod.rs"]
  scanner --> extractor["extractor/mod.rs"]
  extractor --> compiler["compile.ts"]
  compiler --> css["CSS généré"]
  vite["Vite adapter"] --> compiler
  upgrade["Upgrade CLI"] --> compiler
```

## Trying it
No command documented in the README: see tailwindcss.com.

## Cost and gotchas
Free under MIT. A build step is required in the web project.

## What it is not
Not a component library: no ready-made button. The classes weigh down the markup.

## Alternatives
No alternative repository named in the README.

## For you
Only useful if you write a web front end yourself; otherwise, nothing to follow.
