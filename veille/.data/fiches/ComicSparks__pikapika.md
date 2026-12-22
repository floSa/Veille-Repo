---
schema: 1
depot: ComicSparks/pikapika
source_readme_sha: e97007cafb060f27
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# ComicSparks/pikapika

> **Lecteur de bandes dessinées multiplateforme en Flutter avec logique réseau en Rust.**

## Le problème
Non documenté : le README est le texte par défaut d'un nouveau projet Flutter.

## Ce que ça fait vraiment
D'après le code, des écrans Dart appellent des API Rust générées par flutter_rust_bridge pour le réseau et la base de données. Des dossiers Android, iOS, Windows et Linux portent l'application, et un module Go sert à publier les builds.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> reader["ComicReaderScreen.dart"]
  reader --> method["lib/basic/Method.dart"]
  method --> api["lib/src/rust/api/comic.dart"]
  api --> frb["frb_generated.dart"]
  script["scripts/build-android.sh"] --> upload["upload_asset/main.go"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Il faut Flutter et Rust pour compiler. Aucune licence déclarée : pas de droit de réutilisation. La source des contenus affichés n'est pas documentée.

## Ce que ce n'est pas
Pas un projet documenté ni une bibliothèque réutilisable.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : sans documentation ni licence, et sans lien avec la data ou l'IA.

