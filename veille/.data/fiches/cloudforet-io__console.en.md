# cloudforet-io/console

> **Web console** of the Cloudforet platform, with its Mirinae design system, for its operators.

## The problem
Cloudforet's backend services need a web interface.
Without it, they can only be driven through the API.

## What it actually does
A Turborepo monorepo: `apps/web` consumes Mirinae, `core-lib`, `utils` and `language-pack`.
Storybooks document the components, `deploy/helm` deploys.
The per-environment JSON configuration is merged with `default.json`, with an API mock mode.

## How it is wired
```mermaid
flowchart TD
  WEB["apps/web"] --> MIR["packages/mirinae"]
  WEB --> CORE["packages/core-lib"]
  WEB --> LNG["packages/language-pack"]
  MIR --> FND["packages/mirinae-foundation"]
  TURBO["turbo.json"] --> WEB
  HELM["deploy/helm"] --> WEB
```

## Trying it
```bash
npm install
npm run start:web
```

## Cost and gotchas
The Cloudforet backend services must be running first. The amcharts license is an optional configuration field to check depending on your use.

## What it is not
Not a standalone tool: without a backend, the console only shows simulated data if the mock is configured.

## Alternatives
Not documented.

## For you
Skip it unless you run Cloudforet: it is a platform's interface, not a data building block.
