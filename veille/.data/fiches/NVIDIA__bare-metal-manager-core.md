---
schema: 1
depot: NVIDIA/bare-metal-manager-core
source_readme_sha: be12b8962ba29c79
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# NVIDIA/bare-metal-manager-core

> **Microservices qui automatisent le cycle de vie de serveurs IA bare-metal, pour opérateurs de datacenter.**

## Le problème
Sans outil intégré, découverte, firmware, isolation entre locataires et effacement se font par scripts et procédures manuelles à chaque rack.

## Ce que ça fait vraiment
Découvre les serveurs par Redfish, provisionne les DPU BlueField, isole les réseaux par locataire, aligne les firmwares et efface les machines libérées. Un cœur Rust porte l'état et pilote le matériel ; une API REST en Go l'expose. Le dépôt a déménagé vers `dsx-ai-factory/infra-controller`.

## Comment c'est branché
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

## Essayer
```bash
kind create cluster --name nico
dev/deployment/devspace/bootstrap-prereqs.sh
devspace deploy
```

## Coût et pièges
Docker, kind, kubectl, helm et devspace pour l'essai sur matériel simulé. En production : cluster d'au moins trois nœuds, PostgreSQL, Vault, Temporal ; l'image RMS demande une clé NGC.

## Ce que ce n'est pas
Ce n'est pas un ordonnanceur : Kubernetes ou SLURM tournent au-dessus. Il ne configure pas les switchs physiques.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller si tu exploites des GPU en propre, car il vise les fermes IA multi-locataires ; inutile pour qui loue du cloud.

