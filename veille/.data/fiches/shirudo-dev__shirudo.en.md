# shirudo-dev/shirudo

> Linux platform that deploys signed BPF micro-patches and proves their state through TPM attestation.

## The problem
Fixing a kernel or application flaw without rebooting or a full update, and being able to prove what is running on each machine.

## What it actually does
The operator builds and signs "upatches" (BPF, Livepatch, userspace patches) and pushes them to an OCI registry. Each node pulls them as a one-off command, with no daemon. The kernel verifies the signature; a per-boot TPM register enables an attestation verifiable offline. Targets: x86-64, arm64, riscv64.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Opérateur"] --> B["upatch signé"]
  B --> C["Registre OCI"]
  C --> D["Nœud cible : pull"]
  D --> E["Vérif. keyring BPF"]
  D --> F["shirudo attest (TPM)"]
```

## Trying it
No command documented in the README excerpt: it points to a local VM quickstart and an online lab.

## Cost and gotchas
Requires a Linux kernel and compatible hardware (TPM for attestation). The "Project status" section is empty in the README. 210 open issues, repository created in October 2026.

## What it is not
Not a data or AI tool. It is a system security building block, which locks the node from the initrd.

## Alternatives
No alternative named in the README.

## For you
Ignore for now: it is kernel security outside your data/MLOps scope, and the project status is not filled in.
