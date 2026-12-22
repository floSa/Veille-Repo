# NASA-AMMOS/plandev-ui

> **Web client** for PlanDev (formerly Aerie), NASA's space mission planning.

## The problem
Modelling, simulating and planning a mission requires a dedicated interface.

## What it actually does
SvelteKit application: routes, components and stores communicate with the PlanDev backend.
Tested end to end with Playwright.
The old name Aerie persists in places.

## How it is wired
```mermaid
flowchart TD
  R["src/routes"] --> C["src/components"]
  C --> S["src/stores"]
  S --> U["src/utilities"]
  U --> T["src/types"]
  E["e2e-tests"] --> R
```

## Trying it
```sh
nvm use
npm install
npm run dev
```

## Cost and gotchas
Node, Java, Docker and a local clone of the PlanDev backend are required.

## What it is not
Not usable without the backend.
Sequence editing belongs to a separate product, SeqDev.

## Alternatives
Not documented.

## For you
Skip: a domain tool for space missions, with no data or AI building block.
