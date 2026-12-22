---
schema: 1
depot: wordpress-mobile/WordPress-iOS
source_readme_sha: d44ecb6033613ed4
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, clé d'API]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# wordpress-mobile/WordPress-iOS

> Code source des applications WordPress et Jetpack pour iPhone, destiné aux contributeurs.

## Le problème
Gérer un site WordPress depuis un navigateur mobile est peu pratique. Ce dépôt permet de construire et corriger l'application dédiée.

## Ce que ça fait vraiment
Il contient le code de l'application, des widgets de statistiques et des paquets Swift modulaires. Des tests couvrent application et modules. Buildkite et fastlane compilent, testent et publient. La connexion passe par OAuth sur WordPress.com.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["Sources/Jetpack et Sources/WordPress"] --> WP["WordPress/Classes"]
  WP --> MS["Modules/Sources"]
  EXT["JetpackStatsWidgets"] --> MS
  T["Tests/KeystoneTests"] --> WP
  BK[".buildkite/pipeline.yml"] --> FL["fastlane/Fastfile"]
  FL --> SRC
```

## Essayer
```bash
rake dependencies
rake init:oss
rake xcode
```

## Coût et pièges
Xcode et la version de Ruby du dépôt sont requis, plus des identifiants d'application WordPress.com. Seul le compte créateur peut alors se connecter.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque réutilisable ni le serveur WordPress. Pour simplement utiliser l'application, compiler ne sert à rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : application mobile sans lien avec la donnée, à consulter seulement pour étudier un gros projet Swift.

