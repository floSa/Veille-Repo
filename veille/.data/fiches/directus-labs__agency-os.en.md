# directus-labs/agency-os

> Complete website, CRM and client portal **template** for digital agencies, on Nuxt and Directus.

## The problem
An agency often assembles CRM, project tracking, invoicing and website from separate tools.

## What it actually does
Website with page builder and blog, CRM, proposals, tasks and invoices.
Authenticated client portal with Stripe payment.
Directus backend (PostgreSQL tested), Nuxt frontend, template applied by CLI.

## How it is wired
```mermaid
flowchart TD
  CMP["nuxt/components"] --> TYP["types/schema.ts"]
  CMP --> UT["utils"]
  TYP --> TPL["directus/template"]
  DC["docker-compose.yaml"] --> TPL
  RS["calculate-invoice.ts"] --> TPL
```

## Trying it
```bash
cd .directus
docker compose up
npx directus-template-cli@latest apply
pnpm i
pnpm dev
```

## Cost and gotchas
Directus Cloud is only free for 14 days. When self-hosting, no support without an Enterprise licence; Stripe takes its fees.

## What it is not
Not a ready-to-use SaaS: you have to install, configure and host it.
The repository's MIT licence does not cover Directus.

## Alternatives
Not documented in the README.

## For you
Skip it unless you set up a consulting business: it is an agency management tool, with no data or AI side.
