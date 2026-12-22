---
schema: 1
depot: hackclub/hackatime
source_readme_sha: b15c9bec345b0d7d
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [matière insuffisante]
verdict: surveiller
---

# hackclub/hackatime

> **Suivi du temps de code compatible WakaTime, développé par Hack Club.**

## Le problème
Mesurer son temps de code par projet demande un service qui reçoit les plugins d'éditeurs.
Le README ne détaille rien de plus.

## Ce que ça fait vraiment
Une API Rails reçoit les signaux envoyés par les éditeurs.
Des jobs de fond calculent classements et exports.
Une interface Svelte les affiche.

## Comment c'est branché
```mermaid
flowchart TD
  FRONT["app/javascript"] --> CTRL["app/controllers"]
  CTRL --> MOD["app/models"]
  CTRL --> JOB["app/jobs"]
  JOB --> MOD
  MOD --> DB["db/schema.rb"]
  API["swagger/v1"] --> CTRL
```

## Essayer
Aucune commande documentée dans le README ; voir `DEVELOPMENT.md`.

## Coût et pièges
Auto-héberger suppose une application Ruby on Rails et sa base de données. L'installeur est dans un dépôt séparé, hackclub/hackatime-setup.

## Ce que ce n'est pas
Ce n'est pas un plugin d'éditeur.
La documentation d'exploitation n'est pas dans le README.

## Alternatives
Aucune citée ; la compatibilité visée est celle de WakaTime.

## Pour toi
À surveiller si tu veux héberger tes statistiques de code ; le README seul ne permet pas d'évaluer l'effort.

