# asterdex/api-docs

> **API documentation** for the Aster exchange platform, for spot and futures integrators.

## The problem
Integrating an exchange requires an exact reference of endpoints and versions.

## What it actually does
V3 references recommended for futures and spot, with test networks, in English and Chinese.
Old V1 references, RPC documentation and demos for key registration, consolidation and deposit.
This repository contains no implementation of the API.

## How it is wired
Diagram based on the README links.
```mermaid
flowchart TD
D["Intégrateur"] --> R["README.md"]
R --> F["Futures V3"]
R --> S["Spot V3"]
R --> L["V1 (Legacy)"]
R --> P["aster-chain-rpc.md"]
R --> C["demo/consolidation.js"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Since September 2026, authenticated V3 calls require a prior deposit from the main wallet.
V1 key creation has been discontinued since March 2026; trading involves real funds.

## What it is not
Not an SDK.
No license declared.

## Alternatives
None named in the README.

## For you
Skip, unless you have a data collection project on Aster, since the documentation only applies to this platform.
