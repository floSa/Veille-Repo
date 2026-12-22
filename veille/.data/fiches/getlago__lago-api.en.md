# getlago/lago-api

> **Billing back end** for usage-based and subscription pricing, an open source alternative to Stripe Billing.

## The problem
Billing by consumption means counting events and managing complex price grids. Developing it yourself is a source of errors.

## What it actually does
Rails application: REST and GraphQL requests, Kafka messages and scheduled tasks call business services. Data goes into Postgres or ClickHouse, and asynchronous work goes through Sidekiq.

## How it is wired
```mermaid
flowchart TD
  rest["config/routes : REST"] --> services["app/services"]
  gql["app/graphql"] --> services
  kafka["karafka.rb"] --> services
  clock["clock.rb"] --> jobs["app/jobs : Sidekiq"]
  services --> jobs
  services --> models["app/models"]
  models --> ch["ClickHouse"]
```

## Trying it
No command documented in the README, which points to the wiki for the development environment.

## Cost and gotchas
AGPL-3.0 license: a modified and exposed service must publish its code. Ruby environment with several databases and queues to operate.

## What it is not
It is not a payment provider, and this repository contains only the API, not the whole Lago product.

## Alternatives
No alternative repository named; the README only positions itself against Stripe Billing.

## For you
Keep an eye on it if you need to bill an AI API by usage, since event metering is its core.
