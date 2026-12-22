---
schema: 1
depot: BenderBlog/traintime_pda
source_readme_sha: 841ad26eb157719c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# BenderBlog/traintime_pda

> **Application Flutter** qui réunit les services universitaires des étudiants de l'université Xidian.

## Le problème
Les informations d'emploi du temps, notes et vie du campus sont réparties entre plusieurs systèmes.

## Ce que ça fait vraiment
Affiche cours, examens, notes, salles libres, bibliothèque, électricité du dortoir et carte du campus.
Les pages s'appuient sur des controllers puis sur `lib/repository`, qui interroge les systèmes de l'école.
Sans télémétrie ; Android et iOS, avec builds Windows et Linux communautaires.

## Comment c'est branché
```mermaid
flowchart TD
  MN["lib/main.dart"] --> PG["lib/page"]
  PG --> CT["lib/controller"]
  CT --> RP["lib/repository"]
  RP --> MD["lib/model"]
  PB["pigeon_bridge"] --> IO["ios/ClasstableWidget"]
  MN --> AD["android/app"]
```

## Essayer
Aucune commande documentée ; le README cite seulement Flutter 3.47.0 comme environnement de compilation.

## Coût et pièges
Réservée aux comptes Xidian ; documentation en chinois.
Licence MPL-2.0 par fichier, avec des parties MIT ou Apache-2.0 ; vérifier l'en-tête `SPDX`.

## Ce que ce n'est pas
Pas une application universelle ni officielle de l'université.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : service propre à un campus ; seuls les composants d'emploi du temps sont réutilisables.

