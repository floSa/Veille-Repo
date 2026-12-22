---
schema: 1
depot: DependencyTrack/hyades
source_readme_sha: 1a0081cd16b9c38d
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [archivé, matière insuffisante]
verdict: ignorer
---

# DependencyTrack/hyades

> **Dépôt compagnon archivé** de Dependency-Track v5, surtout de la documentation de conception.

## Le problème
Il fallait documenter la conception de la future version 5 à côté du code.

## Ce que ça fait vraiment
Décrit l'exécution durable, l'analyse de vulnérabilités et les notifications.
`mkdocs.yml` assemble ces pages avec le démarrage Docker Compose, l'exploitation et l'API.
Le développement actif est passé dans DependencyTrack/dependency-track.

## Comment c'est branché
```mermaid
flowchart TD
  mk["mkdocs.yml"] --> ix["architecture/index.md"]
  ix --> de["durable-execution.md"]
  ix --> va["vulnerability-analysis.md"]
  qs["quickstart.md"] --> dc["docker-compose.quickstart.yml"]
  dc --> ops["operations/scaling.md"]
  ops --> api["openapi-v2.yaml"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, Apache-2.0. Dépôt archivé : issues et pull requests vont au dépôt principal.

## Ce que ce n'est pas
Ce n'est pas Dependency-Track à installer.
Le contenu peut être périmé.

## Alternatives
- DependencyTrack/dependency-track : dépôt où vit le développement actuel, à préférer.

## Pour toi
Ignorer : archivé ; pour suivre les dépendances, aller directement sur dependency-track.

