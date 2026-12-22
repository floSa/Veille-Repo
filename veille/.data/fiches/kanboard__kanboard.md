---
schema: 1
depot: kanboard/kanboard
source_readme_sha: 2559998a4cf3104c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# kanboard/kanboard

> **Gestion de projet Kanban auto-hébergée et sobre**, pour petites équipes.

## Le problème
Les outils de gestion de tâches en SaaS sont lourds et gardent les données chez eux.

## Ce que ça fait vraiment
Application PHP à tableaux Kanban, avec actions automatiques, API JSON-RPC, plugins et notifications.
En mode maintenance : petits correctifs de l'auteur, évolutions selon les contributions.

## Comment c'est branché
```mermaid
flowchart TD
  C["Navigateur"] --> IDX["index.php"]
  API["jsonrpc.php"] --> PROC["app/Api/Procedure"]
  IDX --> CTRL["app/Controller"]
  CTRL --> ACT["app/Action"]
  CTRL --> MOD["app/Model"]
  PROC --> MOD
  MOD --> PDB["libs/picodb"]
```

## Essayer
Aucune commande dans le README, qui renvoie à la documentation (installation et Docker).

## Coût et pièges
Gratuit, MIT. PHP et base de données à maintenir si l'on n'utilise pas l'image Docker.

## Ce que ce n'est pas
Ce n'est pas un projet en évolution active : pas de grandes nouveautés attendues.
Ce n'est pas une suite de gestion complète.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : un Kanban léger avec API, utilisable en homelab, à condition d'accepter qu'il n'évoluera guère.

