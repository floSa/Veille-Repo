# ethereum/ethereum-org-website

> **Code of the site** ethereum.org, the Ethereum community's multilingual portal, open to contributors.

## The problem
A worldwide community needs an up-to-date, translated information portal.
This repository lets it be maintained through contributions.

## What it actually does
Next.js application assembling components, translations, content and data for each language.
Netlify preview deployments for each pull request.
Unit, end-to-end and Storybook tests.
The master branch is deployed continuously.

## How it is wired
```mermaid
flowchart TD
  NET["netlify/edge-functions"] --> PX["proxy.ts"]
  PX --> LOC["app/[locale]"]
  LOC --> CMP["src/components"]
  LOC --> CT["public/content"]
  I["src/intl"] --> LOC
  API["app/api"] --> DL["src/data-layer"]
```

## Trying it
```bash
corepack enable
pnpm install
cp .env.example .env.local
pnpm dev
```

## Cost and gotchas
Free. Building all languages is slow: limit with NEXT_PUBLIC_BUILD_LOCALES=en.
The translation programme no longer takes new translators.

## What it is not
It is not the code of the Ethereum blockchain.
Not a generic site template ready for reuse.

## Alternatives
not documented in the README.

## For you
Skip, except as an example of large-scale Next.js internationalisation: nothing about data or AI.
