# nammayatri/nammayatri

> **Open mobility platform**, commission-free for drivers, born for auto-rickshaws.

## The problem
Ride-hailing intermediaries take commissions and dictate terms to drivers.

## What it actually does
The repository holds a backend and a frontend, with their build instructions.
The part visible in the analysed code is test tooling: dashboard, API scenarios, mock servers and load tests.
The core of the service is not described in the excerpts.

## How it is wired
```mermaid
flowchart TD
  D["App.tsx"] --> L["local-api/server.py"]
  L --> R["stage_runner.py"]
  R --> S["spec_loader.py"]
  D -.-> M["mock-servers/server.py"]
  D -.-> T["load-test-service"]
  M --> P["stripe.py"]
```

## Trying it
No command in the README: see the Backend and Frontend READMEs.

## Cost and gotchas
AGPL-3.0 licence: a modified service exposed over a network must publish its code.
Mapping and cloud represent an operating cost.

## What it is not
It is not software ready to deploy with one command.

## Alternatives
None named in the README.

## For you
Skip it unless you are looking for a large mobility system to study: nothing directly useful for AI.
