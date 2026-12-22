---
schema: 1
depot: HapeLee/legado-with-MD3
source_readme_sha: 98567a317b2d9cdf
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, télémétrie]
verdict: ignorer
---

# HapeLee/legado-with-MD3

> **Une application Android de lecture** de livres locaux et de contenus web, refonte Material Design 3.

## Le problème
Le lecteur Legado d'origine a une interface datée.
Lire à la fois des fichiers locaux et des sources web demande un outil configurable.

## Ce que ça fait vraiment
Lit TXT et EPUB, et des contenus web selon des règles que l'utilisateur importe.
Ajoute statistiques de lecture, mode manga, livre audio, mise en page tablette et support de manette.
Migration en cours des vues classiques vers Jetpack Compose.

## Comment c'est branché
```mermaid
flowchart TD
  user["Lecteur"] --> reader["ReadBookController.kt"]
  reader --> model["ReadBook.kt"]
  model --> db["AppDatabase.kt"]
  src["BookSourceRepository.kt"] --> web["Sites web"]
  user --> audio["BaseReadAloudService.kt"]
  audio --> tts["HttpReadAloudService.kt"]
```

## Essayer
Aucune commande : les versions sont publiées sur GitHub Releases et Telegram.

## Coût et pièges
Gratuit, sous GPL-3.0 ; thèmes dynamiques indisponibles avant Android 12.
Le README signale de possibles statistiques et rapports de plantage (Firebase Crashlytics) ; la légalité des règles importées est à ta charge.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de livres : aucune source n'est incluse.

## Alternatives
- gedoor/legado : le projet d'origine, si tu veux ses thèmes officiels.
- Luoyacheng/legado : variante avec davantage de fonctions d'extension.

## Pour toi
À ignorer : application de lecture Android, sans lien avec la data ou l'IA.

