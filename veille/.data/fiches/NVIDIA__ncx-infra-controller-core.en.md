# NVIDIA/ncx-infra-controller-core

> **Former name of NVIDIA Infra Controller, automation of bare-metal AI servers for operators.**

## The problem
Commissioning and recycling GPU servers between tenants requires manual procedures and in-house scripts.

## What it actually does
Same tree as NICo: Rust controller (API, database, BMC drivers) and Go REST API. It discovers the hardware, provisions the DPUs, isolates the networks and wipes the disks on release. The code has moved to `dsx-ai-factory/infra-controller`.

## How it is wired
```mermaid
flowchart TD
  RAPI["rest-api/api"] --> SITE["site-agent"]
  SITE --> API["crates/api-core"]
  CLI["crates/admin-cli"] --> API
  API --> DB["crates/api-db"]
  API --> BMC["crates/bmc-drivers"]
  BMC --> BF["bluefield"]
  HELM["helm"] --> API
```

## Trying it
```bash
kind create cluster --name nico
dev/deployment/devspace/bootstrap-prereqs.sh
devspace deploy
```

## Cost and gotchas
Docker, kind, kubectl, helm and devspace. Production requires a cluster of at least three nodes and third-party services; update the URLs after the move.

## What it is not
It is not a project distinct from NICo, only another name for the same tree. It is not a workload scheduler.

## Alternatives
None named in the README.

## For you
Skip this name, since it is a duplicate of NICo: following the current repository is enough.
