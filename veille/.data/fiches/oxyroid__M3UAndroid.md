---
schema: 1
depot: oxyroid/M3UAndroid
source_readme_sha: ba616f05a9e333e5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé, matière insuffisante]
verdict: ignorer
---

# oxyroid/M3UAndroid

> **Un lecteur IPTV sans publicité pour téléphones, tablettes et téléviseurs Android.**

## Le problème
Lire ses propres listes IPTV sur Android et TV sans application encombrée de publicité.

## Ce que ça fait vraiment
Lit les flux de listes fournies par l'utilisateur.
Propose un système d'extensions pour ajouter des sources.
Se décline en application téléphone et application TV, organisées en modules Gradle.

## Comment c'est branché
```mermaid
flowchart TD
  A1["app/smartphone"] --> B1["business/playlist"]
  A2["app/tv"] --> B1
  B1 --> D1["data/src"]
  D1 --> E2["extension/runtime"]
  E2 --> E1["extension/api"]
  E3["extension/sdk-android"] --> E1
```

## Essayer
Aucune commande documentée. APK via les releases GitHub ou les versions nightly.

## Coût et pièges
Gratuit, mais aucun contenu fourni : il faut ses propres listes. Dépôt archivé, GPL-3.0.

## Ce que ce n'est pas
Ce n'est pas un service de chaînes de télévision.
Il n'est plus maintenu en l'état du dépôt.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : application de loisir archivée, sans rien à réutiliser pour la data ou l'IA.

