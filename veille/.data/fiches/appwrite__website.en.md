# appwrite/website

> **SvelteKit code of the appwrite.io site, home page and documentation, for Appwrite contributors.**

## The problem
A company has to publish and maintain its marketing site and documentation. This repository is Appwrite's own, not a generic template.

## What it actually does
Serves the home page, the documentation and, according to the README, a future blog. The pages in `src/routes` are fed by Markdoc content, compiled by Vite, then served by `server/main.js`. Deployment goes through Docker, a Helm chart and Terraform. The repository is archived.

## How it is wired
```mermaid
flowchart TD
  MD["src/markdoc et src/partials"] --> ROUTES["src/routes"]
  LIB["src/lib"] --> ROUTES
  VITE["vite.config.ts"] --> ROUTES
  ROUTES --> SRV["server/main.js"]
  DOCK["Dockerfile"] --> SRV
  HELM["deploy/website"] --> DOCK
  TF["terraform/"] --> HELM
```

## Trying it
```bash
bun install
bun run dev
```

## Cost and gotchas
You need Bun and a `.env` file created from `.env.example`. No license declared, so reuse is not authorized by default.

## What it is not
It is not Appwrite the backend, only its site. The repository is archived: nothing will evolve there.

## Alternatives
None named in the README.

## For you
Skip, as it is a vendor's archived site, unlicensed, with no data or AI use.
