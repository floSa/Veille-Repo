# themesberg/flowbite-svelte

> Svelte **component library** on Tailwind CSS, for web interface developers.

## The problem
Recoding buttons, tables, modals and menus on every project takes time.

## What it actually does
Provides official Flowbite components for Svelte: forms, tables, modals, navigation, date picker.
All interactivity is handled by Svelte.
The same repository hosts the documentation site, tested with vitest and playwright.

## How it is wired
```mermaid
flowchart TD
  TYP["src/lib/types.ts"] --> LIB["src/lib/ composants"]
  LIB --> IDX["src/lib/index.ts"]
  RTE["src/routes/"] --> LIB
  MDS["mdsvex.config.js"] --> RTE
  TST["src/tests/ vitest"] --> LIB
  E2E["e2e/ playwright"] --> RTE
```

## Trying it
No command documented in the README, which refers to flowbite-svelte.com.

## Cost and gotchas
Free under MIT. Assumes a Svelte project with Tailwind CSS and Node.

## What it is not
It is not usable outside Svelte.
It is not a dashboard tool: no chart component is listed in the README.

## Alternatives
None named in the README.

## For you
Worth watching if you build a Svelte front end for a model demo, otherwise of no use in Python.
