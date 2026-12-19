# monid-ai/monid

> Declarative connector layer giving agents a single access point to more than 2,000 API tools.

## The problem
Each API provider (web search, enrichment, media) has its own authentication, schemas and billing model, which locks the choice of a provider into the code.

## What it actually does
Describes each provider and endpoint declaratively (TypeScript, Zod): request, inputs, outputs and a usage model billed on the raw response. A common engine runs everything. The hosted platform offers `discover` (ranking by price, health, latency), `inspect` and the call. The repository is used to write and test connectors with recorded responses.

## How it is wired
```mermaid
flowchart LR
  DEF["connectors/ provider.ts + endpoint.ts"] --> COMP["shared/compiler"]
  COMP --> ENG["engine/ (validation, transport, usage)"]
  ENG --> VND["API du fournisseur"]
  FIX["fixtures/*.json"] --> TEST["deno task test"]
  ENG --> TEST
```

## Trying it
```bash
git clone https://github.com/monid-ai/monid.git
cd monid
deno task check && deno task test
deno task catalog providers
```

## Cost and gotchas
Deno 2.x required (missing from the list). A real call requires the provider's key (for example `TINYFISH_CREDENTIALS_API_KEY`). The hosted service meters every call and is not in this repository. Contributed connectors are reviewed by hand by the publisher.

## What it is not
It is not the platform: the repository is only the connector layer and the engine. The catalogue of 2,000 tools is that of their service.

## Alternatives
No alternative named in the README; "OpenRouter for tools" serves as a point of comparison.

## For you
Worth watching: the idea of a tool directory chosen at call time is useful for agents, but its value depends on a hosted platform you do not control.
