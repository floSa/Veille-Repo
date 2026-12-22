# NVIDIA/bare-metal-manager-core

> **Microservices that automate the lifecycle of bare-metal AI servers, for datacentre operators.**

## The problem
Without an integrated tool, discovery, firmware, tenant isolation and wiping are done with scripts and manual procedures at every rack.

## What it actually does
Discovers servers via Redfish, provisions BlueField DPUs, isolates networks per tenant, aligns firmware and wipes released machines. A Rust core holds the state and drives the hardware; a Go REST API exposes it. The repository has moved to `dsx-ai-factory/infra-controller`.

## How it is wired
```mermaid
flowchart TD
  RAPI["rest-api/api"] --> SITE["site-agent"]
  SITE --> API["crates/api-core"]
  API --> DB["crates/api-db"]
  API --> BMC["crates/bmc-drivers"]
  BMC --> BF["bluefield"]
  PXE["pxe"] --> BF
  HELM["helm"] --> API
```

## Trying it
```bash
kind create cluster --name nico
dev/deployment/devspace/bootstrap-prereqs.sh
devspace deploy
```

## Cost and gotchas
Docker, kind, kubectl, helm and devspace for a trial on simulated hardware. In production: a cluster of at least three nodes, PostgreSQL, Vault, Temporal; the RMS image requires an NGC key.

## What it is not
It is not a scheduler: Kubernetes or SLURM run on top. It does not configure the physical switches.

## Alternatives
None named in the README.

## For you
Watch if you operate your own GPUs, since it targets multi-tenant AI farms; useless if you rent cloud.
