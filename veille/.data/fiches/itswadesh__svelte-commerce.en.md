# itswadesh/svelte-commerce

> **Headless e-commerce storefront** in SvelteKit, plugged into existing commerce platforms.

## The problem
Rebuilding a fast store forces you to recode the interface for each platform.

## What it actually does
PWA interface whose services go through one connector per platform (26 announced, very variable coverage). By default, it uses the Litekart demo API.

## How it is wired
```mermaid
flowchart TD
  R["src/routes"] --> L["src/lib services"]
  V["vite.config.ts alias connector"] --> L
  K["kitcommerce.config.ts"] --> L
  E[".env.example"] --> V
  L --> B["backend marchand"]
```

## Trying it
```bash
git clone https://github.com/itswadesh/svelte-commerce.git
cd svelte-commerce
cp .env.example .env
npm install
npm run dev
```

## Cost and gotchas
Backend to provide, with settings specific to each. No connector has been tested against a production instance, according to the README.

## What it is not
Neither a backend nor a commerce platform. Only Litekart is complete.

## Alternatives
not documented

## For you
Skip: e-commerce subject, outside data and AI, with unproven connectors.
