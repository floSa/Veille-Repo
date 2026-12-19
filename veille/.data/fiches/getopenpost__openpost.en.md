# getopenpost/openpost

> Open-source social post scheduler with built-in image and video editors, for creators and teams.

## The problem
Scheduling posts takes several separate tools (Buffer, CapCut, Photoshop, Bitly), each with its own subscription.

## What it actually does
Write a thread or post once, adapt it per network, schedule it on a calendar or in queues. Image and video editors in the browser, media library, tracked links with QR codes, messaging, analytics. Visual workflows (GitHub releases, RSS), REST API, TypeScript SDK, CLI, MCP and n8n.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Interface web] --> B[OpenPost]
  B --> C[(PostgreSQL)]
  B --> D[Stockage média local]
  B --> E[Réseaux sociaux / Zernio]
  F[API / SDK / CLI / MCP] --> B
```

## Trying it
The README points to the documentation for self-hosting: Docker Compose launches a container with PostgreSQL and local storage. No command appears there.

## Cost and gotchas
Hosted: 14-day trial with a credit card, or waitlist. Self-hosted: free, PostgreSQL 17 can be external. Zernio is a third-party service (affiliate link). Network connections require developer apps or a Zernio key.

## What it is not
Not a data analysis tool: AI is only used to draft ideas. The AI features require separate configuration. Migrating from v7 requires a procedure.

## Alternatives
- Buffer: the tool OpenPost replaces, cited in the README.

## For you
Ignore: a marketing tool unrelated to data or MLOps, apart from its MCP server.
