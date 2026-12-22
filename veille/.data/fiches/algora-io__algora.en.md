# algora-io/algora

> Open source **bounty and hiring platform**, for companies and contributing developers.

## The problem
Rewarding external contributors means managing bounties, payments and compliance. Hiring based on their contributions is manual.

## What it actually does
A web application for posting job offers, contracts and bounties. A GitHub app that creates bounties and tips on issues and PRs. Payment processing and compliance. Self-hostable, or usable on Algora.io.

## How it is wired
```mermaid
flowchart TD
  B["Navigateur"] --> EP["lib/algora_web endpoint.ex"]
  EP --> UI["Controllers et LiveViews"]
  UI --> DOM["lib/algora contextes"]
  DOM --> DB["Postgres via repo.ex"]
  DOM --> GH["integrations/github client.ex"]
  DOM --> PSP["lib/algora/psp Stripe"]
```

## Trying it
```sh
git clone git@github.com:algora-io/algora.git && cd algora
cp .env.example .env && direnv allow .env
make postgres
make install
make server
```

## Cost and gotchas
You need Docker, Elixir, Erlang and Node.js. Full use requires a GitHub app, a Stripe account, S3 storage and a tunnel for webhooks. AGPL-3.0 obliges you to publish the modifications of an exposed service.

## What it is not
Not a simple bounty bot: it is a full application with payments. The matching and automatic candidate screening features are described for the hosted Algora.io, not guaranteed when self-hosting.

## Alternatives
No alternative named in the README.

## For you
Skip as a work tool: the Elixir stack and the marketplace do not serve a data project, unless you are looking for bounties as a contributor.
