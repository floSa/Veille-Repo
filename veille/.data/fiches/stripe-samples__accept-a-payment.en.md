# stripe-samples/accept-a-payment

> **Stripe payment integration examples** for the web, for developers getting started.

## The problem
Choosing among Stripe's APIs and wiring them correctly is not obvious on a first try.

## What it actually does
Four integrations: hosted Checkout page, Elements with Checkout Sessions, Payment Element and custom flow.
Each has a client and a server, in several languages.
rspec and Playwright tests and Dev Containers come with them.

## How it is wired
```mermaid
flowchart TD
  envx[".env.example"] --> cserver["custom-payment-flow/server"]
  custom["custom-payment-flow"] --> cclient["custom-payment-flow/client"]
  custom --> cserver
  cclient --> cserver
  spec["spec"] --> custom
  pw["playwright"] --> cclient
  devc[".devcontainer"] --> cserver
```

## Trying it
```bash
stripe login
stripe samples create accept-a-payment
export STRIPE_PUBLISHABLE_KEY=pk_test_...
export STRIPE_SECRET_KEY=sk_test_...
```

## Cost and gotchas
Stripe account and keys required; Stripe charges fees on real payments. Codespaces is billed.
Run `stripe login` before creating the sample.

## What it is not
These are teaching demos, not a payment module ready to deploy.
They only work with Stripe.

## Alternatives
None named in the README.

## For you
Skip unless you occasionally need to take payments, since payment integration is not data work.
