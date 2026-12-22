# vercel-labs/ai-cli

> AI-related **command-line tool**, published by Vercel Labs and sparsely documented here.

## The problem
Undocumented: the provided README is reduced to a pointer to `packages/ai-cli/README.md`.

## What it actually does
A Turborepo monorepo whose core is `packages/ai-cli`, with a Next.js site in `apps/web`. A skill in `skills/ai-cli` describes the tool to coding agents. The command's features are not known.

## How it is wired
```mermaid
flowchart TD
  R2["package.json"] --> R1["turbo.json"]
  R1 --> P1["packages/ai-cli"]
  R1 --> W1["apps/web"]
  P2["packages/typescript-config"] --> P1
  K1["skills/ai-cli"] --> P1
  K2[".agents/skills"] --> K1
```

## Trying it
No command documented.

## Cost and gotchas
Cost and required keys are undocumented. No licence declared, so no explicit right to reuse.

## What it is not
These elements do not say what the tool actually does: read the package README before any use.

## Alternatives
None named in the README.

## For you
Only worth watching, long enough to read the package README, given the lack of material and licence.
