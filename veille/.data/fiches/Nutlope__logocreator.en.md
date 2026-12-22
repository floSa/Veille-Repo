# Nutlope/logocreator

> **Web logo generator using an image model, with brand kit export.**

## The problem
Getting a logo and its variants without a graphic designer takes a long time.
Online services often require an account.

## What it actually does
Generates logos with FLUX.2 pro on Together AI, edits them with FLUX.1 Kontext.
Exports to SVG and PNG, accepts a reference logo and shows the approximate cost.
Next.js application; Clerk authentication and Upstash rate limiting are optional.

## How it is wired
```mermaid
flowchart TD
  CMP["app/components"] --> API["app/api"]
  CMP --> HK["use-brand-kit.ts"]
  HK --> LIB["app/lib"]
  API --> LIB
  PRX["proxy.ts"] --> API
  ENV[".env.example"] --> API
```

## Trying it
```bash
git clone https://github.com/Nutlope/logocreator
pnpm install
pnpm dev
```

## Cost and gotchas
A Together AI key is mandatory (`TOGETHER_API_KEY`), each generation is billed.
No licence: reusing the code is not permitted by default.

## What it is not
Not a local model: everything goes to Together.
No guarantee that the logo is original enough for a trademark filing.

## Alternatives
None cited in the README.

## For you
Skip as a technical building block: a mere wrapper around an image API, without a licence.
