# mRs-/Black-Friday-Deals

> A list of Black Friday deals on macOS and iOS software and books.

## The problem
End-of-year software deals are scattered.

## What it actually does
Lists offers with codes, by category: development, AI, marketing, security.
Contributions go through pull requests and are validated by scripts.
A static site is generated from the same data.

## How it is wired
```mermaid
flowchart TD
  CAT["deals/categories.yml"] --> SL["scripts/lib/catalog.mjs"]
  D["deals/2026"] --> SL
  SL --> VAL["validate.mjs"]
  SL --> BR["build-readme.mjs"]
  D --> SITE["site/build.mjs"]
  TS["tests/catalog.test.mjs"] --> SL
```

## Trying it
No command documented for the user; deployment is done through GitHub Actions.

## Cost and gotchas
Free to browse. The README shows 2025 offers with deadlines that have probably expired.

## What it is not
Not a verified comparison tool: offers are submitted by contributors, often for their own products.

## Alternatives
None named in the README.

## For you
Skip it: seasonal and commercial interest, no technical value.
