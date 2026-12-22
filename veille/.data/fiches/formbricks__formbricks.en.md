# formbricks/formbricks

> **Self-hostable survey platform for collecting feedback in apps and websites.**

## The problem
Collecting user feedback with a proprietary tool hands the data to a third party.

## What it actually does
No-code editor, templates, surveys by link, email, website or app with targeting, collaboration and integrations (Slack, Notion, n8n). Next.js application with PostgreSQL via Prisma.

## How it is wired
```mermaid
flowchart TD
  WEB["apps/web"] --> DB["packages/database"]
  WEB --> SUR["packages/surveys"]
  SUR --> UI["packages/survey-ui"]
  WEB --> AZ["authzed"]
  HELM["charts/formbricks"] --> WEB
  DK["docker-compose.dev.yml"] --> WEB
```

## Trying it
```bash
pnpm install
pnpm go
```

## Cost and gotchas
Core under AGPLv3; `apps/web/modules/ee` is under an Enterprise license with a paid key. The local stack includes many Docker services.

## What it is not
Not entirely free software, nor resellable as white label. Code contributions are accepted only exceptionally.

## Alternatives
None named with a repository in the README.

## For you
A solution for collecting human feedback on an AI product while keeping the data, at the price of a stack to operate.
