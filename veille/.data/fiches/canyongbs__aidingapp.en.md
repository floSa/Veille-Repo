# canyongbs/aidingapp

> **Multi-tenant Laravel helpdesk** with an AI assistant, as SaaS or self-hosted.

## The problem
Support requests, service contracts and assets are tracked in separate tools.

## What it actually does
Manages contacts, requests, SLAs, changes, assets, knowledge base, tasks and messaging.
Modules in `app-modules`, tenant and landlord databases, portals and JavaScript widgets on the API routes.

## How it is wired
```mermaid
flowchart TD
  P["portals et widgets"] --> R["routes api.php"]
  R --> A["app"]
  A --> M["app-modules"]
  A --> T["app/Multitenancy"]
  M --> D["database/migrations"]
  K["docker web worker scheduler"] --> A
```

## Trying it
No command in the README; it refers to a "Local Setup" guide.

## Cost and gotchas
Elastic License 2.0 (source available, not open source). Recommended deployment on AWS, Azure and Cloudflare, at your expense.

## What it is not
Not free to resell as a managed service.
The AI assistant relies on external cloud services.

## Alternatives
Not documented.

## For you
Skip: a full PHP helpdesk, with no particular value for a data or MLOps profile.
