---
schema: 1
depot: hyphae/APIS
source_readme_sha: e50bbbb9d36077cf
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# hyphae/APIS

> **Plateforme de partage d'énergie** entre batteries de micro-réseaux, pour communautés et chercheurs.

## Le problème
Le surplus solaire d'une maison ne profite pas directement au voisin en manque.

## Ce que ça fait vraiment
Le même logiciel sur chaque batterie décide des échanges, par contrôle à courant constant.
Des modules (tableau de bord, web, émulateur) sont assemblés par des scripts.
Ce dépôt n'est que le point d'entrée, qui démarre MongoDB puis les composants distants.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> R["runner.sh"]
  R --> M["mongodb/start.sh"]
  M --> DB["mongodb/db"]
  MK --> S["mongodb/stop.sh"]
  D["docs/INSTALL_DOCKER.md"] --> MK
```

## Essayer
```bash
git clone https://github.com/hyphae/APIS.git
cd APIS
make build
make run
make stop
```

## Coût et pièges
L'interface d'administration d'exemple utilise `admin/admin` : à changer avant toute exposition.
Le réel exige des batteries et convertisseurs DC/DC compatibles.

## Ce que ce n'est pas
Pas un système de vente au réseau électrique.
L'optimisation par IA est annoncée, non livrée.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf projet énergie : l'émulateur peut fournir des données, mais ce n'est pas un outil data.

