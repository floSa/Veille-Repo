# NVIDIA/infra-controller

> **Zero-trust automation of the lifecycle of bare-metal AI servers, for operators.**

## The problem
Each AI rack requires discovery, firmware alignment, tenant isolation and sanitisation, which general-purpose tools do not cover together.

## What it actually does
NICo handles Redfish discovery, DPU provisioning, Ethernet, InfiniBand and NVLink isolation, attestation, updates and wiping. NICo Flow extends operations to the rack. The README announces the move to `dsx-ai-factory/infra-controller`.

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
Local trial with Docker, kind, helm and devspace. In production: three Kubernetes nodes, compatible hardware and third-party services to run yourself.

## What it is not
It is not a scheduler nor an application tenancy manager. Default isolation assumes BlueField DPUs.

## Alternatives
None named in the README.

## For you
Watch, since it is the layer beneath Kubernetes in a GPU farm, useful only to MLOps on your own infrastructure.
