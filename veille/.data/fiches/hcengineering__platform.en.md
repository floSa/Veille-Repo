# hcengineering/platform

> Self-hosted **business application platform** (projects, CRM, chat, HR), for technical teams.

## The problem
Tracking projects, customers and discussions in separate tools scatters the information.
Hosted services impose their terms.

## What it actually does
Rush monorepo with interface plugins, models, servers and services.
Services run in containers with MongoDB, Elasticsearch and MinIO.
A typed API client enables integrations.
The README declares this repository frozen and the hosted service shut down.

## How it is wired
```mermaid
flowchart TD
  RJ["rush.json"] --> PL["plugins/"]
  PL --> PK["packages/ui"]
  PL --> MD["models/"]
  MD --> FD["foundations/"]
  RJ --> SV["server/"]
  SV --> PD["pods/"]
  DV["dev/ docker-compose"] --> PD
```

## Trying it
```bash
npm install -g @microsoft/rush
rush install
rush build
sh ./scripts/fast-start.sh
```

## Cost and gotchas
Node 20.11.0, Docker and a GitHub Packages token; about 35 GB of WSL disk for a local deployment.
No email sending locally.

## What it is not
No longer a project maintained here: development continues in Platform-Collective/platform.
To only host it, go through huly-selfhost.

## Alternatives
- Platform-Collective/platform: repository designated for the continuation.
- huly-selfhost: hosting without modifying the code.

## For you
Ignore this repository: it is frozen, look at the successor if the tool interests you.
