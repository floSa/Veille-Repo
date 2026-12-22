# DavidHDev/vue-bits

> **Collection of animated Vue components** to copy into your Vue or Nuxt projects.

## The problem
Writing text animations, backgrounds and interface effects yourself takes time.

## What it actually does
More than 90 components configurable through props, the official port of React Bits.
Each component in `src/content` is described in `src/constants`, then converted into a `public/r` registry installable via jsrepo.
A Vite site presents the demos.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> APP["src/App.vue"]
  APP --> DEMO["src/demo"]
  CONST["src/constants"] --> DEMO
  DEMO --> CONT["src/content"]
  CONT --> GEN["generateComponent.js"]
  GEN --> REG["public/r"]
```

## Trying it
No command documented in the README; the steps are on each component's page (vue-bits.dev).

## Cost and gotchas
Free. The licence is not recognised by GitHub: read it before commercial use.

## What it is not
Not a complete design system or a forms library.

## Alternatives
React Bits: the original version, for a React project.

## For you
No data interest; keep it only to dress up a Vue demo.
