# unovue/inspira-ui

> **Collection of animated components** for Vue and Nuxt, to copy and adapt into your project.

## The problem
Polished visual components exist mostly for React, not for Vue.

## What it actually does
Offers Vue components inspired by Aceternity UI and Magic UI, plus original creations.
You pick and adapt each component instead of installing a whole library.
The Nuxt site documents in English, French and Chinese.
A script generates the component registry.

## How it is wired
```mermaid
flowchart TD
  CONF["nuxt.config.ts"] --> PAGES["app/pages"]
  PAGES --> COMP["app/components"]
  COMP --> COMPOS["app/composables"]
  CONTENT["content/fr"] --> PAGES
  BUILD["build-registry.mts"] --> REG["registry/index.ts"]
  COMP --> REG
```

## Trying it
No command documented in the README, which points to the online documentation.

## Cost and gotchas
Free, under MIT. You need a Vue or Nuxt project. The copied code is then yours to maintain.

## What it is not
It is not a complete UI kit with forms and tables. It cannot be used with React.

## Alternatives
No repository named with its path in the README, which cites Aceternity UI, Magic UI and shadcn-vue as inspirations.

## For you
Skip unless you are dressing up a model demo in Vue; for a data prototype, something like a simple page is enough.
