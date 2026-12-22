# Rocketseat/frontend-challenge

> **Brief for a front-end technical test** used in hiring, with a small supporting GraphQL API.

## The problem
A recruiter needs a common exercise to assess front-end candidates.

## What it actually does
Asks for a mugs and t-shirts e-commerce site with a paginated catalogue, filters, search and cart.
Requires Next.js, TypeScript, styled-components and local storage.
Provides a GraphQL API whose data is in `api/db.js`.
The solution is for the candidate to write.

## How it is wired
Minimal diagram based on the code.
```mermaid
flowchart TD
  A["README.md"] --> C["api/db.js"]
  D["api/package.json"] --> C
  E["solution du candidat"] --> D
  F["yarn start"] --> D
```

## Trying it
```bash
cd api
yarn start
```

## Cost and gotchas
Node and yarn. The fallback URL on Heroku is not guaranteed.
The repository has not moved since 2024.

## What it is not
Not an application nor a model codebase.
Not a course: no answer key.

## Alternatives
None named in the README.

## For you
Skip: a front-end hiring exercise in Portuguese, which teaches nothing about data or AI.
