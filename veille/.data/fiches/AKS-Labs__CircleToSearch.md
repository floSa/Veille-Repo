---
schema: 1
depot: AKS-Labs/CircleToSearch
source_readme_sha: 033696f8156b8678
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# AKS-Labs/CircleToSearch

> **Application Android pour encercler une zone d'écran et la chercher ou en extraire le texte.**

## Le problème
La fonction équivalente de Google est réservée à certains appareils et à son seul moteur.

## Ce que ça fait vraiment
Recherche d'image vers Google Lens, Bing, Yandex, TinEye, ChatGPT ou Perplexity.
OCR hors ligne avec Tesseract, modèles importables, et lecture de codes.
Se déclenche par la barre d'état, une bulle ou comme assistant par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> abld["app/build.gradle.kts"]
  abld --> asrc["app/src"]
  asrc --> osrc["OCR-translation/src"]
  bind["bindings-bindgen"] --> osrc
  ver["libs.versions.toml"] --> abld
```

## Essayer
Aucune commande documentée : installer depuis F-Droid ou Google Play.

## Coût et pièges
Gratuit, Android 10 minimum. La recherche d'image envoie la zone choisie au moteur retenu ; seuls OCR et QR restent locaux.

## Ce que ce n'est pas
Ce n'est pas une recherche entièrement hors ligne ni un modèle de vision local.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Ignorer, car c'est un utilitaire de téléphone, sans usage dans un pipeline data.

