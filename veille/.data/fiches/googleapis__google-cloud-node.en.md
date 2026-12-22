# googleapis/google-cloud-node

> Monorepo of the Google Cloud Node.js client libraries, for developers on that platform.

## The problem
Calling Google Cloud APIs by hand requires authentication, serialization and retries.
Each service has its own surface.

## What it actually does
It publishes one npm package per service, including Vertex AI, BigQuery, Speech, Vision or Document AI.
Most packages are generated from service definitions, some are written by hand.
Each library states a stable or preview level.

## How it is wired
```mermaid
flowchart TD
  lib["librarian.yaml"] --> gen["core/generator"]
  gen --> pk["packages"]
  core["core/common"] --> pk
  core --> hw["handwritten"]
  ws["pnpm-workspace.yaml"] --> pk
  rel["release-please-config.json"] --> pk
```

## Trying it
No installation command in the part of the README that was read, which points to the npm packages of each service.

## Cost and gotchas
The libraries are free under Apache-2.0, but you need a Google Cloud project and service calls are billed.

## What it is not
Neither a single SDK nor an emulator of the services.
Preview packages are not at the stable level.

## Alternatives
None named in the part of the README that was read.

## For you
Keep an eye on it: useful if you call Vertex AI from Node; in a Python data pipeline, this repository does not serve you directly.
