---
schema: 1
depot: wger-project/flutter
source_readme_sha: 7400c236abe75d58
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# wger-project/flutter

> **Application** mobile de suivi d'entraînement, poids et alimentation, cliente du serveur wger.

## Le problème
Noter ses séances et ses repas dans une application propriétaire laisse ses données à un tiers.

## Ce que ça fait vraiment
Suit exercices, séances, poids et plans alimentaires.
Dialogue en REST avec le serveur wger et synchronise via PowerSync.
Disponible sur Play Store, F-Droid, App Store et Flathub.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> CORE["lib/core"]
  CORE --> FEAT["lib/features"]
  FEAT --> DB["lib/database"]
  DB --> PS["lib/powersync"]
  TST["test"] --> FEAT
```

## Essayer
Aucune commande dans le README : installation par les magasins d'applications.

## Coût et pièges
Gratuit, mais l'application repose sur un serveur wger, à héberger ou tiers.

## Ce que ce n'est pas
Pas le serveur, qui vit dans un autre dépôt.
Pas un outil de coaching ou de conseil médical.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer pour ton métier ; utile seulement comme application personnelle de sport.

