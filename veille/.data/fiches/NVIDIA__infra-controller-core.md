---
schema: 1
depot: NVIDIA/infra-controller-core
source_readme_sha: be12b8962ba29c79
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# NVIDIA/infra-controller-core

> **Autre nom de NVIDIA Infra Controller, gestion de serveurs IA bare-metal pour opérateurs.**

## Le problème
Les infrastructures GPU à grande échelle demandent d'enchaîner découverte, firmware, isolation réseau et effacement de façon fiable.

## Ce que ça fait vraiment
Même arbre que NICo : `crates/` porte le contrôleur Rust, `rest-api/` la façade REST en Go. Une demande traverse le site-agent jusqu'à `api-core`, qui parle aux BMC et aux DPU. Trois phases : ingestion, provisionnement, exploitation.

## Comment c'est branché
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

## Essayer
```bash
kind create cluster --name nico
dev/deployment/devspace/bootstrap-prereqs.sh
devspace deploy
```

## Coût et pièges
L'essai local utilise des hôtes simulés mais demande Docker et kind. La production exige trois nœuds, PostgreSQL, Vault et Temporal.

## Ce que ce n'est pas
Ce n'est pas un projet séparé. Il n'installe ni UFM, ni NMX-C, ni Cumulus Linux et ne gère pas l'ordonnancement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer ce nom, car c'est un doublon de NICo : le suivre deux fois n'apporte rien.

