# tinacms/tinacms

> **Git-backed headless CMS, for visually editing Markdown and JSON content.**

## The problem
Non-technical contributors don't know how to edit Markdown files in a repository.

## What it actually does
Manages Markdown, MDX, JSON and YAML, exposes them through a GraphQL API with references between documents, and offers an optional live preview. pnpm monorepo with Astro, Next, SvelteKit and Hugo examples.

## How it is wired
```mermaid
flowchart TD
  NEXT["examples/next"] --> TINA["packages/tinacms"]
  ASTRO["examples/astro"] --> TINA
  TINA --> INT["packages/@tinacms"]
  V4["packages/v4"] --> INT
  CTA["packages/create-tina-app"] --> NEXT
  PW["playwright/tina-playwright"] --> TINA
```

## Trying it
```bash
npx create-tina-app@latest
```

## Cost and gotchas
The repository is under Apache-2.0; the TinaCloud service mentioned has its own terms, not detailed here. A v4 is in preparation.

## What it is not
Not a classic content database: the source remains files. Not a site generator on its own.

## Alternatives
None named in the README.

## For you
Keep in mind if a non-technical team needs to edit versioned documentation; no direct contribution to ML.
