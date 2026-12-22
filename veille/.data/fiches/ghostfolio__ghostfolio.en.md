# ghostfolio/ghostfolio

> Self-hostable **web application for tracking** wealth (stocks, ETFs, cryptocurrencies).

## The problem
Tracking positions spread over several platforms ends up in a fragile spreadsheet.

## What it actually does
Records transactions and accounts, computes performance and flags static risks.
Import and export, REST API with token, experimental MCP server.
Angular and NestJS, with PostgreSQL, Prisma and Redis.

## How it is wired
```mermaid
flowchart TD
  CL["apps/client Angular"] --> API["apps/api NestJS"]
  CL --> UI["libs/ui"]
  API --> COM["libs/common"]
  API --> PR["prisma/schema.prisma"]
  DK["docker-compose.yml"] --> API
  IA["Client MCP"] --> API
```

## Trying it
```bash
cp .env.example .env
docker compose -f docker/docker-compose.yml up -d
```
Then open http://localhost:3333.

## Cost and gotchas
Free self-hosted; the hosted Premium offering is paid.
The first account created becomes administrator.

## What it is not
Not a broker nor a financial advisor: no orders are placed.
OIDC, MCP and several APIs remain experimental.

## Alternatives
None named in the README.

## For you
Keep an eye on it: a useful example of an MCP server with fine-grained permissions on sensitive data, and a personal tool if you invest.
