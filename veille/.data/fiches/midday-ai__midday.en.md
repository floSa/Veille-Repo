# midday-ai/midday

> **Business management** for freelancers: time, invoices, receipt matching and financial assistant.

## The problem
A freelancer juggles several tools for time, invoices and accounting documents.

## What it actually does
Time tracking, automatic matching of invoices and transactions, document vault, CSV export.
An assistant answers questions about spending (Gemini and OpenAI mentioned).
Invoicing is announced as upcoming in the README.

## How it is wired
```mermaid
flowchart TD
  DESK["apps/desktop"] --> DASH["apps/dashboard"]
  DASH --> API["apps/api"]
  API --> DB["packages/db"]
  API --> STORE["packages/app-store"]
  WORK["apps/worker"] --> JOBS["packages/jobs"]
  WORK --> DB
```

## Trying it
No documented command; the local development documentation is in progress.

## Cost and gotchas
Heavy self-hosting: Supabase, Trigger.dev, Resend, Plaid or GoCardLess, Typesense, etc. Commercial use refers to a licence to be negotiated.

## What it is not
Not a full accounting program.
Not a turnkey tool to host on your own.

## Alternatives
None named in the README.

## For you
Worth watching as an example of a TypeScript monorepo with an AI assistant, but too dependent on third-party services to be reused.
