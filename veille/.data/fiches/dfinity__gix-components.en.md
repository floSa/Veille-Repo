# dfinity/gix-components

> **Svelte components** of the Internet Computer's NNS dapp, in maintenance mode.

## The problem
The NNS dapp needs a consistent interface.

## What it actually does
Exports components, icons, stores and light and dark themes.
A demo site showcases them; vitest and Playwright tests.

## How it is wired
```mermaid
flowchart TD
  S["styles"] --> C["src/lib/components"]
  ST["stores"] --> C
  C --> I["src/lib/index.ts"]
  IC["icons"] --> I
  R["src/routes"] --> C
  E["e2e"] --> R
```

## Trying it
```bash
npm i @dfinity/gix-components
npm run dev
npm run package
```

## Cost and gotchas
In maintenance: critical fixes only.

## What it is not
Not a choice for a new project: the authors advise against it.

## Alternatives
Not documented.

## For you
Skip it: a frozen library, advised against by its own authors.
