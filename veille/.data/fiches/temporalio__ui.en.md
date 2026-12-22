# temporalio/ui

> **Web interface** to inspect and drive the workflows of a Temporal server.

## The problem
Without an interface, tracking the state and history of long-running workflows goes through the command line. Debugging a stuck execution is painful.

## What it actually does
A Svelte application, built with Vite and Tailwind, talks to a Go server that relays Temporal's gRPC calls over HTTP. It handles OAuth2 and OIDC authentication with token renewal. It requires Temporal 1.16.0 or later.

## How it is wired
```mermaid
flowchart TD
  ui["src : UI Svelte"] --> api["server : API Go"]
  api --> temporal["Serveur Temporal"]
  plugins["plugins Vite"] --> ui
  tests["tests Playwright"] --> ui
  ci[".github : releases"] --> api
```

## Trying it
```bash
brew install temporal
temporal server start-dev
pnpm install
pnpm dev
```

## Cost and gotchas
MIT license, but a Temporal server must run alongside it. On Windows, automatic startup is not tested enough according to the README.

## What it is not
It is not the orchestrator: without a Temporal server, the interface displays nothing.

## Alternatives
None named in the README.

## For you
Worth watching if you orchestrate durable pipelines with Temporal; on its own, this interface brings nothing to an MLOps project.
