# rk192324217/cubosapiens_world-tools

> **Collection of in-browser tools and games**, open to student contributions.

## The problem
Small online utilities are scattered and often require signing up.

## What it actually does
Gathers standalone applications in Applications/Tools and Applications/Games.
The platform is a Turborepo monorepo with a Next.js frontend and a Hono API.
Most of the mini-applications open with Live Server.

## How it is wired
```mermaid
flowchart TD
  D["turbo.json"] --> A["apps/web Next.js"]
  D --> B["apps/api Hono"]
  C["packages/shared"] --> A
  C --> B
  E["Applications/Tools"] --> A
  F["Applications/Games"] --> A
  A --> B
```

## Trying it
```bash
git clone https://github.com/rk192324217/cubosapiens_world-tools.git
npm install
npm run dev
```

## Cost and gotchas
Node required; the announced stack includes Cloudflare Workers and PostgreSQL. Project tied to GSSoC 2026, with many open issues.

## What it is not
It is not a finished suite of AI tools.
The "AI utilities" are not detailed.

## Alternatives
No alternative named in the README.

## For you
Skip: a training ground for beginner contributors, with no data tool identified.
