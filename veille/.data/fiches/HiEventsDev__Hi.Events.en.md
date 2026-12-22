# HiEventsDev/Hi.Events

> A self-hostable ticketing and event management platform, for organizers who want to keep their data.

## The problem
Online ticketing services take a commission on every ticket and keep the customer data.

## What it actually does
One-off or recurring events, paid, free or tiered tickets, promo codes, embeddable widgets.
Payments go to your Stripe account, with invoices, refunds, and door check-in by camera or scanner.
REST API, webhooks, CSV exports. React frontend, Laravel backend, PostgreSQL and Redis.

## How it is wired
```mermaid
flowchart TD
  FE["Frontend Client React"] -->|REST_API| API["API Server Laravel"]
  API --> CTRL["API Controllers"]
  CTRL --> DS["Domain Services"]
  DS --> REPO["Repositories"]
  REPO --> DB[("Database")]
  DS --> STRIPE["Stripe Integration"]
  DS --> MAIL["Email Service"]
```

## Trying it
```bash
git clone https://github.com/HiEventsDev/hi.events.git
cd hi.events/docker/all-in-one
cp .env.example .env
echo "APP_KEY=base64:$(openssl rand -base64 32)" >> .env
echo "JWT_SECRET=$(openssl rand -base64 32)" >> .env
docker compose up -d
```

## Cost and gotchas
AGPL-3.0 with a mandatory "Powered by Hi.Events" notice; removing it requires a commercial license. Reserved seating and on-site sales require an Enterprise license in production; Stripe takes its fees.

## What it is not
Not entirely free software: some features are under an Enterprise license.
Not a payment provider; Stripe is still needed to take payments online.

## Alternatives
No alternative repository named in the README.

## For you
Worth watching only if you organize events: no connection with data or AI work.
