---
schema: 1
depot: NVIDIA/infra-controller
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

# NVIDIA/infra-controller

> **Automatisation zéro confiance du cycle de vie de serveurs IA bare-metal, pour opérateurs.**

## Le problème
Chaque rack IA impose découverte, alignement des firmwares, isolation entre locataires et assainissement, que les outils généralistes ne couvrent pas ensemble.

## Ce que ça fait vraiment
NICo gère découverte Redfish, provisionnement des DPU, isolation Ethernet, InfiniBand et NVLink, attestation, mises à jour et effacement. NICo Flow étend les opérations au rack. Le README annonce le déplacement vers `dsx-ai-factory/infra-controller`.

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
Essai local avec Docker, kind, helm et devspace. En production : trois nœuds Kubernetes, matériel compatible et services tiers à exploiter soi-même.

## Ce que ce n'est pas
Ce n'est pas un ordonnanceur ni un gestionnaire de tenance applicative. L'isolation par défaut suppose des DPU BlueField.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller, car c'est la couche sous Kubernetes d'une ferme GPU, utile au MLOps d'infrastructure propre uniquement.

