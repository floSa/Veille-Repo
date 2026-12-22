# iview/iview

> **Vue.js 2 interface component library** for web application developers.

## The problem
Building tables, forms and date pickers yourself takes a lot of time.

## What it actually does
It provides Vue components with Less styles, translations and TypeScript declarations.
`src/index.js` exports them, with shared mixins and directives.
It announces support for SSR, Nuxt, TypeScript and Electron.

## How it is wired
```mermaid
flowchart TD
  I["src/index.js"] --> C["src/components"]
  C --> M["mixins/emitter.js"]
  C --> D["directives/clickoutside.js"]
  I --> L["locale/index.js"]
  C --> S["styles/components"]
  T["types/index.d.ts"] --> I
```

## Trying it
```bash
npm install iview --save
```

## Cost and gotchas
Free. License not identified by GitHub, and last push in January 2024.
More than 1,200 open issues; some components do not work on IE.

## What it is not
Not compatible with Vue 3 according to the README, which only cites Vue 1 and 2.
Not a complete application framework.

## Alternatives
- iView-Admin: admin template from the same ecosystem.

## For you
Skip: low-activity Vue 2 components, to avoid for a new model dashboard.
