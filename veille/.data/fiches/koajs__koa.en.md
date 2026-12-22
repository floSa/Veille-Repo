# koajs/koa

> **Minimal HTTP framework** for Node.js, based on a middleware stack.

## The problem
Chaining processing before and after an HTTP request becomes confusing with nested callbacks.

## What it actually does
Async middlewares run downstream then come back up to adjust the response.
A `ctx` object brings together request and response.
Core of about 570 lines, with no middleware provided.

## How it is wired
```mermaid
flowchart TD
  H["serveur HTTP Node.js"] --> A["application.js"]
  A --> C["context.js"]
  C --> Q["request.js"]
  C --> R["response.js"]
  A --> M["middlewares"]
  M --> C
```

## Trying it
```bash
npm install koa
npm test
```

## Cost and gotchas
Node 18 or later. Routing, body parsing and other features have to be added through third-party middlewares.

## What it is not
Not a complete framework. The old middleware signature was removed in v3.

## Alternatives
Express: mentioned through a Koa guide aimed at its users.

## For you
Skip: to expose a model, a Python framework remains more direct.
