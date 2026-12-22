---
schema: 1
depot: zzanehip/The-OldOS-Project
source_readme_sha: 03e5145b4d900531
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# zzanehip/The-OldOS-Project

> Recréation en SwiftUI de l'interface d'iOS d'il y a dix ans, pour nostalgiques et curieux.

## Le problème
Retrouver l'ancien iOS demande un vieil iPhone.
Et peu d'exemples montrent comment reproduire un système entier en SwiftUI.

## Ce que ça fait vraiment
Imite l'écran d'accueil, l'écran de verrouillage et les applications d'origine.
La plupart des applications exploitent les données du téléphone (musique, plans, web, météo).
Le code est rangé par application, avec des composants d'interface communs.
La version 2.0 l'adapte aux appareils récents, iOS 26 compris.

## Comment c'est branché
```mermaid
flowchart TD
  XP["OldOS.xcodeproj"] --> AD["AppDelegate.swift"]
  AD --> AS["AppStore.swift"]
  AS --> AX["Assets et ecrans"]
  FL["fastlane"] --> XP
  TU["OldOSTests"] --> AS
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. La compilation passe par Xcode, donc par un Mac.
Aucune licence déclarée : « open source » dans le texte ne donne pas de droit de réutilisation.

## Ce que ce n'est pas
Pas un système d'exploitation ni un émulateur : c'est une application qui en imite un.
Certaines applications ne sont pas terminées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : démonstration d'interface mobile, sans licence et hors du champ data / IA.

