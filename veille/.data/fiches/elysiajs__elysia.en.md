# elysiajs/elysia

> **TypeScript web framework** for Bun, aimed at API developers.

## The problem
Writing a typed API with validation often forces you to duplicate types and checking code.

## What it actually does
From the code: `index.ts` declares the routes, `sucrose.ts` analyses the handlers and `compose.ts` generates the processing. Validation goes through the type system; adapters target Bun, Cloudflare Workers and the web standard.

## How it is wired
```mermaid
flowchart TD
  I["index.ts"] --> S["sucrose.ts"]
  S --> C["compose.ts"]
  C --> SC["schema.ts"]
  SC --> T["type-system"]
  I --> B["adapter/bun"]
  I --> CF["cloudflare-worker"]
```

## Trying it
```bash
bun create elysia app
```

## Cost and gotchas
Free under MIT. Bun is required for the creation command.

## What it is not
Not a Python framework, nor a complete solution with a database. The README documents almost nothing and points to the site.

## Alternatives
Not documented.

## For you
Skip if you serve your models in Python, FastAPI remaining more natural than this TypeScript framework.
