---
schema: 1
depot: Aidoku/Aidoku
source_readme_sha: cc42dbd5eed7e32f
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

# Aidoku/Aidoku

> **Lecteur de mangas** libre pour iOS, iPadOS et macOS.

## Le problème
Lire ses mangas locaux et ses serveurs personnels sans publicité demande une application dédiée.

## Ce que ça fait vraiment
Lit des CBZ, se connecte à Komga, Kavita et Suwayomi, charge des sources externes en WASM, télécharge, suit la lecture et propose un dictionnaire par OCR.

## Comment c'est branché
```mermaid
flowchart TD
  A["Aidoku/App"] --> F["Aidoku/Features"]
  F --> C["Aidoku/Core"]
  E["Aidoku/Extensions"] --> F
  E --> C
  T["ArchiveTests.swift"] --> C
  P["project.pbxproj"] --> A
```

## Essayer
Aucune commande documentée : TestFlight, AltStore ou IPA depuis les releases.

## Coût et pièges
Installation hors App Store à gérer soi-même. Les nightlies peuvent gêner les mises à jour.

## Ce que ce n'est pas
Pas un fournisseur de contenus. AltStore PAL n'est pas pris en charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : loisir sur mobile, sans rapport avec ton métier.

