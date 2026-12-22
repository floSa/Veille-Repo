# appwrite/console

> **Web administration interface for an Appwrite instance, written in SvelteKit.**

## The problem
Configuring an Appwrite backend through the API alone is impractical.

## What it actually does
Provides Appwrite's graphical interface, built with Svelte and SvelteKit, served by nginx in Docker. Playwright journeys test it. The repository is archived.

## How it is wired
```mermaid
flowchart TD
  HK["src/hooks.server.ts"] --> RT["src/routes"]
  RT --> LB["src/lib"]
  LB --> TH["src/themes"]
  VC["vite.config.ts"] --> BJ["build.js"]
  BJ --> DK["Dockerfile"]
  E2["e2e/journeys"] --> RT
```

## Trying it
No command documented in the README.

## Cost and gotchas
Requires an Appwrite instance. The code is no longer updated in this repository.

## What it is not
It is not Appwrite itself, only its interface. The README does not say where development continues.

## Alternatives
None cited in the README.

## For you
Skip: archived repository and an interface tied to a single product.
