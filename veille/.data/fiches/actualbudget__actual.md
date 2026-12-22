---
schema: 1
depot: actualbudget/actual
source_readme_sha: fd174335284daa65
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# actualbudget/actual

> **Application** de budget personnel par enveloppes, avec données locales et synchronisation.

## Le problème
Les applications de budget gardent tes comptes chez un tiers, souvent sur abonnement.

## Ce que ça fait vraiment
Budget par enveloppes, données en local, synchronisation entre appareils.
Interface de bureau, applications Windows, Mac et Linux, ou serveur Docker.
Monorepo : `loot-core`, client de bureau et serveur de synchronisation.

## Comment c'est branché
```mermaid
flowchart TD
  D["desktop-client"] --> C["component-library"]
  D --> L["loot-core"]
  L --> S["sync-server"]
  DK["Dockerfile"] --> S
  B["bin/"] --> D
```

## Essayer
Aucune commande documentée dans le README : voir les instructions d'installation.

## Coût et pièges
Logiciel gratuit ; hébergement géré autour de 1,50 à 2 dollars par mois chez des tiers.
L'application locale seule évite tout serveur.

## Ce que ce n'est pas
Pas un agrégateur bancaire décrit dans le README, ni un outil de comptabilité d'entreprise.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À garder pour tes finances si tu veux des données exportables et analysables chez toi.

