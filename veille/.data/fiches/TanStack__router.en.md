# TanStack/router

> **Typed router** for React or Solid web applications, with the TanStack Start full-stack framework.

## The problem
Web routers leave URL parameters and loaded data untyped.
Errors only show up at runtime.

## What it actually does
End-to-end types on routes, parameters and loaders; search parameters validated by schema.
Built-in caching, preloading and invalidation; nested layouts and error handling.
TanStack Start adds server rendering, streaming and server functions on top of the router.

## How it is wired
```mermaid
flowchart TD
  RC["packages/router-core"] --> RR["packages/react-router"]
  RC --> RS["packages/solid-router"]
  SPC["packages/start-plugin-core"] --> RG["packages/router-generator"]
  RG --> RR
  RR --> EX["examples/"]
  RR --> E2E["e2e/"]
```

## Trying it
No command documented in the README; it points to the router and Start documentation.

## Cost and gotchas
Free, MIT license. JavaScript project: Node required. More than 800 open issues.

## What it is not
It is not a UI library nor a server state manager (TanStack Query is a separate project).
The README does not document Start's stability status.

## Alternatives
None named in the README for routing.

## For you
Worth watching: useful if you build a React front end around a model, useless for pure data or MLOps work.
