# NYLLON-SOFTWARE/SignuDoc

> Electronic signature application self-hosted on Vercel, a DocuSign alternative for an organization.

## The problem
DocuSign charges per user and per envelope, and hosts your agreements on its side.

## What it actually does
PDF upload, field placement, up to 25 signers, account-free signing links, reminders, templates, bulk sending via CSV, API and webhooks. The final PDF and its audit certificate carry a PAdES seal; the audit is hash-chained. OpenID Connect SSO, two-factor authentication, daily backups.

## How it is wired
```mermaid
flowchart LR
  U["Expéditeur"] --> N["Next.js 16 sur Vercel Functions"]
  N --> D["Neon Postgres"]
  N --> B["Vercel Blob : PDF privés"]
  N --> E["Resend : emails"]
  N --> C["Cron Vercel : rappels, sauvegardes"]
  S["Signataire"] --> N
```

## Trying it
```bash
npm install
cp .env.example .env
npm run db:start   # Postgres in Docker, with the schema applied
npm run dev        # SignuDoc at http://localhost:3000
```

## Cost and gotchas
Free up to about 250 documents per month on the free Vercel, Neon and Resend plans; Vercel Hobby is limited to non-commercial use (Pro at $20 per month). Locally: Node.js 24 and Docker. Going over the limit blocks the service without billing.

## What it is not
No Word, a single PDF per envelope, signature pages in English, no native integration. No advanced or qualified eIDAS signature without a paid provider, not tested in real conditions.

## Alternatives
DocuSign is the product the README compares itself to: more complete (integrations, SMS, identity verification), but billed per seat.

## For you
Ignore: business signature application, outside the data / AI / MLOps scope, and dependent on Vercel, Neon and Resend accounts.
