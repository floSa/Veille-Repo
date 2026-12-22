# DataDog/integrations-core

> **Official integrations** for the Datadog Agent to monitor databases, services and equipment.

## The problem
Collecting metrics from dozens of technologies means writing and maintaining as many probes.
Formats differ from one service to another.

## What it actually does
Each folder contains the Python check for one service (postgres, mysql, snmp, mongo) with its tests.
The checks inherit from a common base and are developed with the `ddev` tool.
They are shipped in the Agent packages.

## How it is wired
```mermaid
flowchart TD
  BASE["datadog_checks_base"] --> PG["postgres/datadog_checks"]
  BASE --> MY["mysql/datadog_checks"]
  BASE --> SN["snmp/datadog_checks"]
  DDEV["ddev/src"] --> DEV["datadog_checks_dev"]
  DEV --> PG
  PG --> REQ["agent_requirements.in"]
```

## Trying it
No command in the README: install the Datadog Agent, which ships these integrations.

## Cost and gotchas
Code under BSD-3-Clause, but sending metrics requires a usage-billed Datadog account and an API key.

## What it is not
Not a standalone monitoring platform.
New integrations are proposed in another repository, `integrations-extras`.

## Alternatives
- DataDog/integrations-extras: for integrations added by contributors.

## For you
Watch it if your production is already on Datadog, and useful as a model of tested Python checks; otherwise irrelevant.
