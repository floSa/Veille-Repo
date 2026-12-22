# sudheerj/javascript-interview-questions

> **JavaScript interview questions and answers** with coding exercises, for developer candidates.

## The problem
Revising JavaScript before an interview requires gathering scattered concepts and examples.

## What it actually does
The README lists questions with answers and snippets: prototypes, closures, equality, currying, pure functions.
Files in `coding-exercise` offer exercises on the event loop, promises, debounce and throttle.
A script regenerates the table of contents.

## How it is wired
```mermaid
flowchart TD
  PKG["package.json"] --> TOC["scripts/toc.mjs"]
  TOC --> R["README.md"]
  R --> E["eventloop-order.js"]
  R --> C["closure-counter.js"]
  R --> D["debounce.js"]
```

## Trying it
No documented command: you read the README.

## Cost and gotchas
Free, but the README promotes partner courses and platforms.
With no declared license, reusing the content is not permitted by default.

## What it is not
Not a progressive course or a language reference.
Some statements oversimplify; check against the specification.

## Alternatives
No alternative named in the README.

## For you
Skip: JavaScript interview revision, far from a data, AI or MLOps profile.
