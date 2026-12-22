---
schema: 1
depot: leminlimez/Pocket-Poster
source_readme_sha: c3679e8c41011b01
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# leminlimez/Pocket-Poster

> **Application iOS qui installe des fonds d'écran personnalisés dans PosterBoard.**

## Le problème
iOS ne permet pas d'importer librement des fonds animés.
Les installer demande des manipulations depuis un ordinateur.

## Ce que ça fait vraiment
Vues SwiftUI pour explorer des fonds d'écran via l'API Cowabunga et convertir des vidéos.
Écrit le résultat dans le modèle PosterBoard, en s'appuyant sur une faille créditée dans le README.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["RootView.swift"] --> CV["ContentView.swift"]
  CV --> NAV["Explore, Video, CarPlay"]
  COW["CowabungaAPI.swift"] --> DM["DownloadManager.swift"]
  DM --> PBM["PosterBoardManager.swift"]
  NAV --> VH["VideoHandler.swift"]
  VH --> RES["Resources/VideoCAML"]
  PBM --> RES
```

## Essayer
Aucune commande documentée : récupérer l'identifiant de l'application avec Nugget depuis un ordinateur.

## Coût et pièges
Un ordinateur reste nécessaire pour l'UUID.
La méthode repose sur une faille : une mise à jour d'iOS peut la fermer.

## Ce que ce n'est pas
Pas une fonction prise en charge par Apple.
Le README ne précise pas les versions d'iOS compatibles.

## Alternatives
leminlimez/Nugget : outil sur ordinateur, déjà requis pour l'étape de mise en route.

## Pour toi
À ignorer : personnalisation d'iPhone, sans utilité data et dépendante d'une faille.

