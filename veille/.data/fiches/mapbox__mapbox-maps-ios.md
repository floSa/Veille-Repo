---
schema: 1
depot: mapbox/mapbox-maps-ios
source_readme_sha: 9c10354def89e6a1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dépend d'un SaaS]
verdict: ignorer
---

# mapbox/mapbox-maps-ios

> **SDK de cartes** interactives Mapbox pour applications iOS natives.

## Le problème
Afficher des cartes vectorielles personnalisées sur iOS demande un moteur de rendu spécialisé.

## Ce que ça fait vraiment
Applique des styles Mapbox à des tuiles vectorielles et les rend avec Metal.
Fournit une application d'exemples et des suites de tests.
Le README s'adresse aux contributeurs et renvoie ailleurs pour l'usage.

## Comment c'est branché
```mermaid
flowchart TD
  P["Package.swift"] --> M["Sources/MapboxMaps"]
  V["Sources/Vendors"] --> M
  E["Sources/Examples"] --> M
  U["Tests unitaires"] --> M
  X["xcodegen"] --> E
  S["scripts/release"] --> F[".fastlane"]
```

## Essayer
Aucune commande dans le README.

## Coût et pièges
L'usage du service Mapbox passe par un compte et un jeton, non détaillés dans le README. La distribution CocoaPods s'arrête en décembre 2026 : migrer vers Swift Package Manager.

## Ce que ce n'est pas
Pas un SDK libre au sens usuel : la licence est à vérifier. Pas multiplateforme.

## Alternatives
- mapbox/mapbox-gl-native-ios : l'ancien dépôt, que celui-ci prolonge.

## Pour toi
Ignorer : développement iOS, loin de la data ; pour des cartes d'analyse, reste côté Python ou web.

