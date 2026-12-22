---
schema: 1
depot: maplibre/maplibre-native
source_readme_sha: bf8c8938fb29b95e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# maplibre/maplibre-native

> Bibliothèque de cartes vectorielles accélérées par GPU pour applications mobiles et bureau.

## Le problème
Mapbox GL Native a quitté l'open source en 2020.

## Ce que ça fait vraiment
Affiche des tuiles vectorielles sur Android, iOS, Node.js, Linux, Windows et macOS.
Cœur C++ avec shaders, adapté par plateforme.
Qt et Compose via des projets dédiés.

## Comment c'est branché
```mermaid
flowchart TD
  INC["include/mln"] --> SRC["src/mln"]
  SH["shaders"] --> SRC
  AND["platform/android"] --> INC
  IOS["platform/ios"] --> INC
  BZL["Bazel / CMake"] --> SRC
  TST["render-test"] --> SRC
```

## Essayer
```bash
bazel run //platform/ios:xcodeproj --@rules_xcodeproj//xcodeproj:extra_common_flags="--//:renderer=metal"
xed platform/ios/MapLibre.xcodeproj
```

## Coût et pièges
Il faut un fournisseur de tuiles et un style ; l'URL de démonstration n'est pas pour la production.

## Ce que ce n'est pas
Pas un service de cartes ni la version web.

## Alternatives
- maplibre-native-qt : intégration Qt.
- MapLibre Compose : interface Compose multiplateforme.

## Pour toi
À surveiller si un projet de données géographiques a une application native ; pour l'analyse, sans besoin.

