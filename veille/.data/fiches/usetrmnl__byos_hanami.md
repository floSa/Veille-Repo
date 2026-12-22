---
schema: 1
depot: usetrmnl/byos_hanami
source_readme_sha: 005c7672519df994
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# usetrmnl/byos_hanami

> **Serveur auto-hébergé pour écrans TRMNL, identique au dépôt Terminus.**

## Le problème
Piloter ses écrans TRMNL via le service hébergé laisse les données chez l'éditeur.

## Ce que ça fait vraiment
Gère appareils, écrans, listes de lecture, extensions et micrologiciels.
Écrit en Ruby avec Hanami, PostgreSQL, Valkey et Sidekiq.
Le README est celui de `usetrmnl/terminus`, vers lequel pointent ses liens.

## Comment c'est branché
```mermaid
flowchart TD
  CR["config.ru"] --> ACT["app/actions"]
  ACT --> CT["app/contracts"]
  ACT --> VW["app/views"]
  ACT --> AS["app/aspects"]
  CR --> SA["slices/authentication"]
  CFG["config/providers"] --> DB["config/db"]
```

## Essayer
```bash
curl https://raw.githubusercontent.com/usetrmnl/terminus/refs/heads/main/scripts/docker/quick.sh | bash
```

## Coût et pièges
Gratuit. Le script rapide ne se relance pas deux fois et sert à l'essai seulement. Le premier inscrit obtient tous les droits.

## Ce que ce n'est pas
Ce n'est pas une version stable : bêta avant 1.0. Il n'y a rien à afficher sans appareil, réel ou virtuel.

## Alternatives
- usetrmnl/terminus : le nom sous lequel le README présente ce serveur.
- pradeepbbl/terminus-kubernetes : déploiement sur Kubernetes.

## Pour toi
Ignorer, et regarder plutôt Terminus si le sujet t'intéresse, car ce dépôt fait doublon.

