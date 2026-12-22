---
schema: 1
depot: ankidroid/Anki-Android
source_readme_sha: c397343275eb95f1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# ankidroid/Anki-Android

> **Portage Android d'Anki** : cartes à répétition espacée pour apprendre et mémoriser sur mobile.

## Le problème
Sans répétition espacée, on oublie vite ce qu'on apprend, et réviser au bon moment à la main est impraticable.

## Ce que ça fait vraiment
Révise des cartes avec l'algorithme FSRS, texte, images, sons et MathJax compris.
Fonctionne surtout hors ligne et synchronise avec AnkiWeb.
Le moteur `libanki` gère collections, ordonnancement et médias sous l'interface.
Un module `api` laisse d'autres applications ajouter des cartes.

## Comment c'est branché
```mermaid
flowchart TD
  DP["DeckPicker.kt"] --> REV["ReviewerFragment.kt"]
  DP --> NE["NoteEditor"]
  REV --> SCH["Scheduler.kt"]
  NE --> LA["LibAnki.kt"]
  LA --> COL["Collection.kt"]
  SY["Sync.kt"] --> LA
  API["AddContentApi.kt"] -.-> LA
```

## Essayer
Aucune commande documentée : installation par Google Play ou F-Droid.

## Coût et pièges
Gratuit. Code en GPL-3.0, avec une partie du back-end en AGPL-3.0 et l'API en LGPL-3.0.
La synchronisation passe par un compte AnkiWeb.

## Ce que ce n'est pas
Pas la version de bureau d'Anki, et pas un générateur de cartes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller comme outil personnel pour mémoriser formules et concepts, pas comme brique technique de projet.

