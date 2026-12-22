# vercel/vercel

> **CLI and builders** for deploying web applications to the Vercel platform.

## The problem
Putting an application and its previews online requires configuring build, hosting and CDN.

## What it actually does
The CLI deploys a project by delegating to builders specific to each framework.
Python and Rust runtimes provide execution.
The repository is a pnpm and turbo monorepo with examples and integration tests.

## How it is wired
```mermaid
flowchart TD
  CLI["packages/cli"] --> BU["packages/build-utils"]
  NX["packages/next"] --> BU
  SB["packages/static-build"] --> BU
  BU --> PYR["python/vercel-runtime"]
  BU --> RS["crates/vercel_runtime"]
  API["api/frameworks.ts"] --> SB
```

## Trying it
```bash
npm i -g vercel
```

## Cost and gotchas
You need a Vercel account; the integration tests create real deployments and require a token.
Billing depends on the platform's plans, not detailed here.

## What it is not
This repository is not the hosting platform, only its client tools and builders.
It does not let you self-host.

## Alternatives
No alternative named in the README.

## For you
Watch: useful for quickly publishing a demo of an AI application, but it ties deployment to a commercial service.
