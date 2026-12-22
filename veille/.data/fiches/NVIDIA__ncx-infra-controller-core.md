---
schema: 1
depot: NVIDIA/ncx-infra-controller-core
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

# NVIDIA/ncx-infra-controller-core

> **Ancien nom de NVIDIA Infra Controller, automatisation de serveurs IA bare-metal pour opérateurs.**

## Le problème
Mettre en service et recycler des serveurs GPU entre locataires demande des procédures manuelles et des scripts maison.

## Ce que ça fait vraiment
Même arbre que NICo : contrôleur Rust (API, base, pilotes BMC) et API REST Go. Il découvre le matériel, provisionne les DPU, isole les réseaux et efface les disques à la libération. Le code a déménagé vers `dsx-ai-factory/infra-controller`.

## Comment c'est branché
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

## Essayer
```bash
kind create cluster --name nico
dev/deployment/devspace/bootstrap-prereqs.sh
devspace deploy
```

## Coût et pièges
Docker, kind, kubectl, helm et devspace. La production exige un cluster d'au moins trois nœuds et des services tiers ; mettre à jour les URL après le déménagement.

## Ce que ce n'est pas
Ce n'est pas un projet distinct de NICo, seulement un autre nom du même arbre. Ce n'est pas un ordonnanceur de charges.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer ce nom, car c'est un doublon de NICo : suivre le dépôt actuel suffit.

