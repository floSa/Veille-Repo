# Chainlift/liftkit

> **UI system for Next.js based on scale and color formulas.**

## The problem
Without design skills, the proportions and spacing of an interface are inconsistent.

## What it actually does
A command copies components and their styles from a registry into the project.
Formulas govern scale, spacing and color ramps.
Unused CSS is removed at build time.

## How it is wired
```mermaid
flowchart TD
  CJ["components.json"] --> RB["registry.js"]
  RB --> RJ["registry.json"]
  RJ --> BTN["button/index.tsx"]
  RJ --> CARD["card/index.tsx"]
  BTN --> CSS["liftkit-core.css"]
  PAGE["src/app/page.tsx"] --> BTN
```

## Trying it
```bash
npm install @chainlift/liftkit --save-dev
npx liftkit init
npm run add all
```

## Cost and gotchas
Free; only Next.js is supported, and a tailwind.config.ts is required.

## What it is not
Not production-ready, according to its authors: a rewrite around Base UI is in progress.

## Alternatives
No alternative named in the README.

## For you
Skip it for now, since the authors themselves advise against using it in production.
