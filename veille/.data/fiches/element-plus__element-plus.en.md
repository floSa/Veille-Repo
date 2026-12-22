# element-plus/element-plus

> Vue 3 **component library** in TypeScript, for web interface developers.

## The problem
Recreating tables, forms and dialogs for every Vue project is costly.
Visual consistency suffers.

## What it actually does
A pnpm monorepo of components built on shared hooks, utilities, translations and styles.
VitePress docs with examples, server rendering tests and a playground.
A migration tool helps move from Element UI.

## How it is wired
```mermaid
flowchart TD
  H["packages/hooks"] --> C["packages/components"]
  U["packages/utils"] --> C
  L["packages/locale"] --> C
  T["packages/theme-chalk"] --> C
  C --> E["docs/examples"]
  B["internal/build-utils"] --> C
```

## Trying it
No command documented in the README, which points to Getting Started and the online playground.

## Cost and gotchas
Free. Vue 3 only; breaking changes from Element UI are listed separately.

## What it is not
Not usable with React or Vue 2.
Official translations limited to English and Chinese for the documentation.

## Alternatives
- Element UI: previous version, for projects still on Vue 2.

## For you
Skip it unless you maintain a Vue UI: for a data dashboard, Python tools are enough.
