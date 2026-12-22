---
schema: 1
depot: rubygems/rubygems.org
source_readme_sha: b58bb2597c417a2e
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# rubygems/rubygems.org

> **Application Rails** qui héberge les paquets Ruby, pour ses mainteneurs et les curieux.

## Le problème
L'écosystème Ruby a besoin d'un dépôt central avec API et pages de projets.

## Ce que ça fait vraiment
Gère les utilisateurs et les pages des gems.
Traite les gems publiés et les stocke sur Amazon S3 en production, sur disque en développement.
Sert un index compact aux clients et dispose d'une interface d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  CTRL["app/controllers"] --> VIEW["app/views"]
  CTRL --> POL["app/policies"]
  CTRL --> MOD["app/models"]
  CTRL --> LIB["lib/compact_index"]
  AVO["app/avo"] --> MOD
  MOD --> DB["db/schema.rb"]
```

## Essayer
Aucune commande documentée dans le README ; la mise en place est décrite dans CONTRIBUTING.md.

## Coût et pièges
Gratuit, MIT. Ruby et l'environnement de développement sont requis ; S3 en production.
Le déploiement suit une liste de contrôle en plusieurs étapes.

## Ce que ce n'est pas
Pas un dépôt privé clé en main à héberger chez soi.
Pas l'outil `gem` en ligne de commande.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À lire comme cas d'étude d'un registre de paquets et de sa sécurité d'approvisionnement, sans usage direct.

