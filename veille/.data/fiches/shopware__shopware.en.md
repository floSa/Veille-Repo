# shopware/shopware

> Headless e-commerce platform built on Symfony and Vue, for merchants and agencies.

## The problem
Building a custom shop requires a cart, an admin area and extension points.

## What it actually does
Provides a ready-to-use shop, also usable as a dependency and development framework.
API-first approach, with storefront and administration, search through Elasticsearch.
Extended through apps (recommended) or plugins with access to the process and the database.

## How it is wired
```mermaid
flowchart TD
  SF["Storefront"] --> CART["Checkout"]
  SF --> AUTH["AuthController.php"]
  ADM["Administration"] --> SRCH["AdminSearcher.php"]
  SRCH --> ES["Elasticsearch"]
  APP["App system"] --> FW["Framework.php"]
  PLG["Plugin.php"] --> FW
```

## Trying it
No command documented in the README: it points to the flex template and the web installer.

## Cost and gotchas
Core under MIT; the cloud offering and some on-premise features are paid.
The real requirement is PHP hosting. Contributing requires signing a CLA.

## What it is not
Not a free turnkey service: self-hosting is your responsibility.
Not a sales analytics tool.

## Alternatives
No competing platform named in the README.

## For you
Skip unless you have an e-commerce assignment: PHP ecosystem, far from a data or AI stack.
