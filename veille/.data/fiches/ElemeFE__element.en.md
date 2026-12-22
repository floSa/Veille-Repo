# ElemeFE/element

> **A UI component library for Vue 2 web applications.**

## The problem
Recreating buttons, tables, selectors and dialogs takes time.
The look ends up inconsistent from one screen to another.

## What it actually does
It provides Vue components importable all at once or one by one.
SCSS themes can be customised, with several languages and TypeScript definitions.
Documentation and examples come with the code.

## How it is wired
```mermaid
flowchart TD
  P["packages/"] --> S["src/"]
  P --> T["theme-chalk"]
  E["examples/"] --> P
  B["build/"] --> P
  TS["test/"] --> P
  TY["types/"] --> P
```

## Trying it
```bash
npm install element-ui -S
```

## Cost and gotchas
Free. The library remains on Vue 2.x, and the last push dates from August 2024.
Nearly 3,000 issues are open.

## What it is not
Does not work with Vue 3.
It is not the React or Angular version, which are separate projects.

## Alternatives
- Element Plus: community project recommended by the README for Vue 3.
- MorJS: recommended for mini-programs.

## For you
Skip it for any new project: Vue 2 is the only target; keep it only to maintain an existing interface.
