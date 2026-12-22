# jscraftcamp/website

> **Static site** of the JS CraftCamp conference, for its organizers and contributors.

## The problem
Publishing a conference's event, sponsors and participants without a server to maintain.

## What it actually does
SvelteKit site built with `adapter-static`. Participants are JSON files validated by a generated schema. Events, team and sponsors come from TypeScript configuration files.

## How it is wired
```mermaid
flowchart TD
  HOME["routes/+page.svelte"] --> COMP["lib/components"]
  PART["participants/+page.server.ts"] --> LIB["participants.ts"]
  LIB --> DATA["participants/"]
  GEN["create-json-schema.ts"] --> SCH["participant-schema.ts"]
  SCH --> LIB
  COMP --> CONF["config/event.ts"]
```

## Trying it
```bash
corepack enable
pnpm install
pnpm run dev
pnpm run test
```

## Cost and gotchas
Free; use the pnpm version pinned in `package.json`. No licence declared.

## What it is not
It is not a reusable conference site template.

## Alternatives
No alternative named in the README.

## For you
Skip: an event site unrelated to data or AI, apart from the idea of validating data with a schema.
