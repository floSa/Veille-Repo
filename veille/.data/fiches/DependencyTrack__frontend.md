---
schema: 1
depot: DependencyTrack/frontend
source_readme_sha: 50f243ad2ebfa17d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# DependencyTrack/frontend

> **Interface web de Dependency-Track, plateforme d'analyse des composants logiciels et risques.**

## Le problème
Suivre les dépendances vulnérables dans la chaîne logicielle demande une vue d'ensemble que les fichiers de verrouillage ne donnent pas.

## Ce que ça fait vraiment
Application Vue avec vues portefeuille, vulnérabilités, politiques et administration.
Elle consomme l'API REST de Dependency-Track, avec authentification OIDC et contrôle des permissions.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.js"] --> R["src/router/index.js"]
  R --> C["DefaultContainer.vue"]
  C --> P["portfolio/projects/Project.vue"]
  C --> V["portfolio/vulnerabilities"]
  C --> A["Administration.vue"]
  P --> API["src/shared/api.json"]
  A --> O["oidcClient.js"]
```

## Essayer
Aucune commande documentée dans le README ; voir le dépôt de documentation.

## Coût et pièges
Gratuit (Apache-2.0), mais inutilisable sans le serveur Dependency-Track.
La v4 arrive en fin de vie en décembre 2026 : migrer vers la v5 (V5_MIGRATION.md).

## Ce que ce n'est pas
Pas l'analyseur lui-même, seulement son interface.

## Alternatives
- DependencyTrack/dependency-track : le dépôt principal, point d'entrée pour évaluer la plateforme.
- DependencyTrack/helm-charts : pour un déploiement Kubernetes.

## Pour toi
Surveiller Dependency-Track dans son ensemble si tu dois tracer les vulnérabilités des dépendances de tes services IA.

