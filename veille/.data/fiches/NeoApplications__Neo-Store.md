---
schema: 1
depot: NeoApplications/Neo-Store
source_readme_sha: 3d6383694c117cee
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# NeoApplications/Neo-Store

> **Client F-Droid pour Android** avec nombreux dépôts intégrés, pour utilisateurs d'applications libres.

## Le problème
Parcourir et mettre à jour des applications libres réparties entre plusieurs dépôts est lent avec un client basique.

## Ce que ça fait vraiment
Synchronise des dépôts F-Droid (environ cent intégrés), propose filtres étendus, thèmes, étiquettes de builds reproductibles, panneau de confidentialité et contrôle des dépôts.

## Comment c'est branché
Schéma simplifié d'après le diagramme.
```mermaid
flowchart TD
  gradle["build.gradle.kts"] --> main["src/main"]
  neo["src/neo"] --> main
  main --> schemas["schemas/ base Room"]
  perm["privapp-permissions-neostore.xml"] --> main
  meta["metadata/"] --> main
  tests["src/test"] --> main
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, licence GPL-3.0. Feuille de route hébergée sur Codeberg.

## Ce que ce n'est pas
Pas un magasin qui héberge ses propres applications : il lit des dépôts tiers, dont la fiabilité reste à juger.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : application mobile grand public, sans rapport avec la data ou le MLOps.

