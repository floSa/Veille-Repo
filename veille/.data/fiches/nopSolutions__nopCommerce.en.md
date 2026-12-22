# nopSolutions/nopCommerce

> **Plugin-based ASP.NET Core online store**, for .NET merchants and integrators.

## The problem
Building catalogue, cart, payment, taxes and shipping yourself is very expensive.

## What it actually does
Storefront and admin with catalogue, orders, taxes, shipping, localisation and permissions.
Payment, shipping and taxes go through plugins; a REST API plugin exists.
SQL Server, PostgreSQL or MySQL databases.

## How it is wired
```mermaid
flowchart TD
  S["Acheteur"] --> WEB["Nop.Web/Controllers"]
  WEB --> CAT["IProductService.cs"]
  WEB --> ORD["IOrderService.cs"]
  PLG["PluginManager.cs"] --> PAY["Payments"]
  PLG --> SHIP["Shipping"]
  CAT --> DATA["Nop.Data"]
```

## Trying it
No command documented in the README; Docker is announced as supported.

## Cost and gotchas
.NET 10 and a database. Marketplace integrations and premium support may be paid.
Read the licence, not identified by GitHub.

## What it is not
It is not a turnkey SaaS: hosting and updates are on you.
Adoption figures are the vendor's.

## Alternatives
No alternative named in the README.

## For you
Skip: .NET e-commerce, unrelated to data or AI work except as a source of business data.
