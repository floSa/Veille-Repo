# alpinejs/alpine

> Lightweight JavaScript **library** that adds interactivity directly in HTML markup.

## The problem
A little interactivity on a page does not justify a full framework and its build chain.

## What it actually does
Directives in the HTML (`x-data`, `x-for`, `x-model`) rely on a reactive system.
Plugins add animated collapse, focus, input masking, morphing and persistence.
One variant complies with strict CSP policies.
The README is mainly a contribution guide to the monorepo.

## How it is wired
```mermaid
flowchart TD
  A["alpine.js"] --> R["reactivity.js"]
  A --> D["directives"]
  A --> M["magics et store.js"]
  D --> E["evaluator.js"]
  P["plugins"] --> A
  B["scripts/build.js"] --> A
```

## Trying it
```bash
npm install
npm run build
```
These commands build the repository; you then include `packages/alpinejs/dist/cdn.js` in a page.

## Cost and gotchas
Free, MIT. Node and npm only to build the repository, not to use the CDN file.

## What it is not
Not a single-page application framework with routing and server rendering.
Usage documentation is outside the README.

## Alternatives
None named in the README.

## For you
A good choice for bringing to life the HTML interface of a small model demo API, with no front-end chain.
