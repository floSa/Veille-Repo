# nuxt-ui-templates/saas

> Nuxt SaaS site template with landing page, pricing, blog and documentation, to kick off a product.

## The problem
Building a SaaS's marketing pages from scratch is repetitive.

## What it actually does
Provides landing, pricing, blog, documentation and changelog pages with Nuxt UI.
Content lives in `content/`, described by collections in `content.config.ts`.

## How it is wired
```mermaid
flowchart TD
  NC["nuxt.config.ts"] --> AV["app/app.vue"]
  AV --> LY["layouts/default.vue"]
  LY --> PG["pages/index.vue"]
  CT["content.config.ts"] --> CI["content/"]
  CI --> PG
  CI --> BL["pages/blog"]
  CI --> DC["pages/docs"]
```

## Trying it
```bash
npm create nuxt@latest -- -t ui/saas
pnpm install
pnpm dev
```

## Cost and gotchas
Node and pnpm; the development server listens on port 3000.

## What it is not
It is not a working SaaS: nothing indicates authentication or payment.

## Alternatives
No alternative named in the README.

## For you
Skip: marketing web template, useful only if you have to dress up a data product with a showcase site.
