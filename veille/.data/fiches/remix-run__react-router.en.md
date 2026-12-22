# remix-run/react-router

> **The router for React, usable as a simple library or as a full framework.**

## The problem
React does not by itself handle URLs, data loading or server rendering.
Wiring this by hand produces repetitive code.

## What it actually does
Three modes exist: framework, data and declarative.
Packages provide the core, the tooling, Node, Express, Cloudflare and Architect adapters, a server and file-based routes.
Server rendering followed by client-side hydration is among the uses.

## How it is wired
```mermaid
flowchart TD
  B["Navigateur"] --> S["react-router-serve"]
  S --> R["entry.server.tsx"]
  R --> H["Réponse HTML"]
  H --> C["entry.client.tsx"]
  N["react-router-node"] --> R
  CF["react-router-cloudflare"] --> R
```

## Trying it
No command documented in the README: it points to the "Getting Started" documentation.

## Cost and gotchas
Free. Major version changes require a migration guide (from v5, v6 or v7).

## What it is not
Not a UI library nor a global state manager.
Framework mode adds its own build tooling: it is not required for simple routing.

## Alternatives
None named in the README.

## For you
Worth watching: useful if you build the React interface of an AI product, but for a model demo, a Python tool is often enough.
