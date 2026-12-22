# NangoHQ/nango

> **API integration and authentication platform for AI agents and products.**

## The problem
Connecting an agent to dozens of APIs requires OAuth, token refresh and rate limit handling.

## What it actually does
Manages OAuth and keys for more than 1,000 APIs, relays requests with retries, and runs TypeScript functions (tools, syncs, webhooks). Compatible with MCP and LangChain.

## How it is wired
```mermaid
flowchart TD
  WEB["packages/webapp"] --> SRV["packages/server"]
  SRV --> SHR["packages/shared"]
  SRV --> DB["packages/database"]
  DK["docker-compose.yaml"] --> SRV
  DOC["docs api-integrations"] --> SHR
```

## Trying it
No shell command in the README: create an account, configure an integration, then call the `@nangohq/node` SDK.

## Cost and gotchas
Elastic license. Free self-hosting has limited features; the rest depends on the plan.

## What it is not
Not an agent framework nor free software in the usual sense. Your customers' tokens pass through this service.

## Alternatives
None named in the README.

## For you
Interesting if an agent has to act on the SaaS accounts of many customers; read the self-hosting limits first.
