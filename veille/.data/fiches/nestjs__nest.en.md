# nestjs/nest

> TypeScript framework for Node.js backends, with modules and dependency injection, for teams that want structure.

## The problem
A Node backend grows fast without structure: validation, authentication and errors end up scattered.

## What it actually does
Provides modules, dependency injection and a defined place for validation, authentication and error handling. Runs on Express, Fastify or `node:http`. Official packages cover databases, queues, MCP, AI (`@nestjs/ai`), webhooks, OpenAPI. A CLI generates the project.

## How it is wired
```mermaid
flowchart TD
  C["Client HTTP"] --> R["Route mapping : routes-mapper.ts"]
  R --> H["Exécution du handler"]
  H --> M["Conteneur de modules : module.ts"]
  M --> P["Instances de providers"]
  H --> A["Adaptateur HTTP : http-adapter.ts"]
```

## Trying it
```bash
npx @nestjs/cli new my-api
cd my-api
npm run start:dev
```

## Cost and gotchas
Free, MIT. Tools that do not emit decorator metadata (like `tsx`) leave injected dependencies `undefined`. NestJS Observe is a separate observability service, free up to 300,000 events per month.

## What it is not
Not a data/AI tool: it is a web backend framework. Paid support and the Observe platform are separate offerings.

## Alternatives
Express: more minimal, no imposed framework. Fastify: lighter, usable as an adapter under Nest.

## For you
Watch: relevant only if you expose APIs in TypeScript; a Python data/AI profile does not need it.
