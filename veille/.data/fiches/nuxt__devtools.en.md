# nuxt/devtools

> **Developer tools built into Nuxt applications, for Vue developers.**

## The problem
Inspecting a Nuxt application by hand slows development.

## What it actually does
Version 4 shows up in the Vite DevTools panel under the Nuxt group.
It is enabled by default and opens with the keyboard.
An API lets modules add their own tools.

## How it is wired
```mermaid
flowchart TD
  CFG["pnpm-workspace.yaml"] --> DT["packages/devtools"]
  DT --> KIT["packages/devtools-kit"]
  DT --> UI["packages/devtools-ui-kit"]
  ONB["devtools-onboard"] --> DT
  PG["playgrounds"] --> DT
  E2E["tests/e2e"] --> PG
```

## Trying it
```js
export default defineNuxtConfig({
  devtools: {
    enabled: true
  }
})
```

## Cost and gotchas
v4 requires Nuxt 4.5 or later (Vite 8).
Anonymous telemetry is enabled; DO_NOT_TRACK=1 turns it off.

## What it is not
Not a tool for frameworks other than Nuxt, nor useful in production.

## Alternatives
No alternative named in the README.

## For you
Skip, unless you build the front end of an AI application in Nuxt.
