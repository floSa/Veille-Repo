# smartstore/Smartstore

> **Modular e-commerce platform** in ASP.NET Core for multilingual, multi-currency shops.

## The problem
Building a shop with catalogue, payment, CMS and marketing forces you to assemble many services.

## What it actually does
Catalogue, variants, orders, multi-store, rules engine, faceted search, REST API, page builder.
AI features generate text and images through external providers. Modules plug into the core, with Docker images.

## How it is wired
```mermaid
flowchart TD
  A["Smartstore.Web"] --> B["Web.Common"]
  B --> C["Smartstore.Core"]
  C --> D["Smartstore noyau"]
  E["Smartstore.Modules"] --> C
  A --> E
  I["docker-compose.yml"] --> A
```

## Trying it
```bash
git clone https://github.com/smartstore/Smartstore.git
```
Then `build/dockerize.linux.sh` or `compose.mysql.sh`, according to the README.

## Cost and gotchas
AGPL to be assessed; marketplace modules may be paid. A MySQL or SQL Server database is needed.
AI features are billed by the chosen provider.

## What it is not
It is not a lightweight solution or a SaaS.
The online demo shares a backend with other testers, and migration is only handled from version 4.2 on.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip unless you have a .NET e-commerce assignment, since the ecosystem is outside your Python stack.
