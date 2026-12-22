---
schema: 1
depot: sonic-net/SONiC
source_readme_sha: 3b9851eb753c7ddc
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: ignorer
---

# sonic-net/SONiC

> **Dépôt de documentation et de gouvernance** du système réseau SONiC pour commutateurs de centres de données.

## Le problème
Les systèmes de commutateurs propriétaires enferment chez un seul constructeur.

## Ce que ça fait vraiment
Héberge documents de conception, gouvernance, liste des plateformes, liens vers les sources et site statique.
Le système décrit tourne sous Linux, chaque fonction dans un conteneur Docker, avec BGP et RDMA.
Le code du système n'est pas dans ce dépôt.

## Comment c'est branché
Schéma simplifié d'après le diagramme du code.
```mermaid
flowchart TD
  R["README.md"] --> SC["sourcecode.md"]
  IDX["index.html"] --> MENU["menu.html"]
  TOC["sonic_docs_toc.md"] --> DOC["doc/"]
  JSON["sonic_image_links.json"] --> GEN["generate_sonic_image_links.sh"]
  GEN --> IMG["sonic_latest_images.html"]
  GOV["governance.md"] --> CTB["CONTRIBUTING.md"]
```

## Essayer
```bash
# Commandes à exécuter sur un commutateur SONiC
show interfaces status
show bgp summary
```

## Coût et pièges
Il faut un commutateur compatible (installation ONIE) ou une machine virtuelle.
Aucune licence déclarée pour ce dépôt.

## Ce que ce n'est pas
Pas une image installable ni le code source.
Pas un outil pour un poste de travail.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, sauf si tu conçois le réseau RDMA d'un cluster de GPU : les documents de conception deviennent alors utiles.

