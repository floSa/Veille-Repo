# NVIDIA/infra-controller-core

> **Another name for NVIDIA Infra Controller, bare-metal AI server management for operators.**

## The problem
Large-scale GPU infrastructure requires chaining discovery, firmware, network isolation and wiping reliably.

## What it actually does
Same tree as NICo: `crates/` holds the Rust controller, `rest-api/` the REST front end in Go. A request goes through the site-agent to `api-core`, which talks to the BMCs and DPUs. Three phases: ingestion, provisioning, operation.

## How it is wired
```mermaid
flowchart TD
  RAPI["rest-api/api"] --> SITE["site-agent"]
  SITE --> API["crates/api-core"]
  WEB["crates/api-web"] --> API
  API --> DB["crates/api-db"]
  API --> BMC["crates/bmc-drivers"]
  PXE["pxe"] --> BF["bluefield"]
  BMC --> BF
```

## Trying it
```bash
kind create cluster --name nico
dev/deployment/devspace/bootstrap-prereqs.sh
devspace deploy
```

## Cost and gotchas
The local trial uses simulated hosts but requires Docker and kind. Production requires three nodes, PostgreSQL, Vault and Temporal.

## What it is not
It is not a separate project. It installs neither UFM, NMX-C nor Cumulus Linux and does not handle scheduling.

## Alternatives
None named in the README.

## For you
Skip this name, since it is a duplicate of NICo: following it twice adds nothing.
