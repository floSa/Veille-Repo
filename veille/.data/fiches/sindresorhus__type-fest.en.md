# sindresorhus/type-fest

> **Collection of TypeScript utility types**, for developers who want to avoid rewriting them.

## The problem
TypeScript lacks many common types, rewritten from project to project.

## What it actually does
Provides types to merge, make optional or read-only, and manipulate strings, arrays and JSON.
Each type lives in its own file, re-exported by `index.d.ts`, with its type tests.
You can add it as a dependency or copy the types you want.

## How it is wired
```mermaid
flowchart TD
  IDX["index.d.ts"] --> SRC["source/*.d.ts"]
  SRC --> INT["source/internal"]
  TD["test-d"] --> SRC
  LP["lint-processors"] --> LR["lint-rules"]
  LR --> SRC
```

## Trying it
```bash
npm install type-fest
```

## Cost and gotchas
Free, CC0. Requires TypeScript 6 or later, ESM, `strict` and `exactOptionalPropertyTypes`.

## What it is not
No runtime code: types only.
Validates no incoming data.

## Alternatives
- ts-extras: by the same author, provides the runtime functions associated with some types.

## For you
Skip if you work in Python, since these types only have an effect in a TypeScript project; useful the day you write a front end.
