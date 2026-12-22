# wireapp/wire-server

> **Backend** of the Wire messenger, for organizations that want to host it themselves.

## The problem
Using a team messenger hosted by a third party exposes conversations to its infrastructure.

## What it actually does
Contains the microservices: accounts (brig), conversations (galley), notifications (gundeck), files, SSO.
Haskell code sharing API libraries, with Cassandra and Postgres.
Provides Helm charts for Kubernetes.

## How it is wired
```mermaid
flowchart TD
  WA["libs/wire-api"] --> BR["brig"]
  WA --> GA["galley"]
  GU["gundeck"] --> GA
  SP["spar : SSO"] --> HS["hscim"]
  BR --> CS["Cassandra et Postgres"]
  GA --> CS
  CH["charts/wire-server"] --> BR
```

## Trying it
```bash
make docker-deps docker-intermediate docker-services
make docker-intermediate docker-services
```

## Cost and gotchas
Compilation is heavy and can run out of memory (error 137). In production, go through `wire-server-deploy` on Kubernetes.
Internal communications are not authenticated: a private network is mandatory.

## What it is not
It is not the client application. The Wire trademark is not licensed, and the license is AGPL.
The `dist/run-services` mode is for local testing, not production.

## Alternatives
None named in the README.

## For you
Skip, because running a Haskell messenger on Kubernetes adds nothing to data or AI work.
