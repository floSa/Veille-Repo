# classroomio/classroomio

> Self-hostable **training platform** for customers, partners and employees, with course authoring tools.

## The problem
Training customers or teams with scattered documents allows neither tracking nor certification.

## What it actually does
Monorepo with a SvelteKit dashboard and a Hono API, PostgreSQL and Redis.
It manages courses, cohorts, learning paths, certificates, branded academies, REST API, webhooks and an MCP server.
An AI tutor and a writing assistant are enabled with a provider key.

## How it is wired
Simplified diagram based on the README, the provided diagram describing an old architecture.
```mermaid
flowchart TD
  U["navigateur"] --> D["apps/dashboard"]
  D --> A["apps/api"]
  A --> P["PostgreSQL"]
  A --> R["Redis"]
  J["apps/jobs"] --> R
  A --> S["stockage S3"]
```

## Trying it
```bash
git clone https://github.com/classroomio/classroomio.git
cd classroomio
cp .env.example .env
./classroomio.sh start
```

## Cost and gotchas
Docker required; the AI assistant bills your OpenAI, Google or Anthropic key.
Change the demo password (`admin@test.com`) and generate the secrets. SSO and token-auth require a `LICENSE_KEY`.

## What it is not
It is not entirely free software: some Enterprise features are behind a key.
Zapier is announced, not delivered.

## Alternatives
Not documented: the README names no competitor.

## For you
Worth watching if you need to train teams on a data product, since self-hosting and the MCP server are useful, but the AGPL and the paid license weigh.
