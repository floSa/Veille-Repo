# unovue/reka-ui

> **Unstyled Vue 3 components**, accessible, for building your own interfaces.

## The problem
Hand-writing keyboard-accessible dialogs, lists and calendars is long and error-prone.

## What it actually does
According to the code: a monorepo in which `packages/core` is the `reka-ui` library.
Compound components (root, trigger, content): dialog, select, tabs, dates, colours.
Shared building blocks for focus, outside dismissal and positioning.
A `packages/plugins` package provides a resolver and the Nuxt integration.

## How it is wired
```mermaid
flowchart TD
  IDX["index.ts"] --> POP["Overlays"]
  IDX --> FORM["Inputs"]
  IDX --> CAL["Dates"]
  POP --> INF["shared primitives"]
  FORM --> CTX["createContext.ts"]
  PLG["packages plugins"] --> IDX
  DOC["docs VitePress"] --> IDX
```

## Trying it
No documented command: the root README only contains a pointer to `./packages/core/README.md`.

## Cost and gotchas
Free (MIT). You need a Vue 3 project; the components come unstyled, for you to dress.

## What it is not
It is neither a ready-to-use graphic kit nor a library for React.
This sheet relies on code analysis, the README being almost empty.

## Alternatives
None named in the README.

## For you
Skip: only useful for Vue front ends, not for the usual Python data interfaces.
