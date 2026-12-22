# fuma-nama/fumadocs

> **Documentation site framework for React and Astro frameworks.**

## The problem
Assembling a React documentation site yourself requires navigation, content and API rendering.

## What it actually does
One core, two interface layers (Radix, Base UI) and OpenAPI and GraphQL generators. Supports Next.js, Astro, Tanstack Start, Waku and React Router.

## How it is wired
```mermaid
flowchart TD
  D["apps/docs"] --> R["packages/radix-ui"]
  R --> C["packages/core"]
  B["packages/base-ui"] --> C
  O["packages/openapi"] --> C
  G["packages/graphql"] --> C
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. All packages are ESM only.

## What it is not
Not a standalone generator for a Python project: you need a React application. The README does not detail the features.

## Alternatives
None named in the README.

## For you
Relevant for documenting an API via OpenAPI if the stack is already React; otherwise the entry cost is too high.
