---
schema: 1
depot: android/platform-samples
source_readme_sha: 6ced0abc55e1fa04
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# android/platform-samples

> **Exemples isolés** d'API de la plateforme Android, classés par thème, pour développeurs mobiles.

## Le problème
La documentation d'une API Android ne montre pas toujours un code minimal qui tourne.

## Ce que ça fait vraiment
Des exemples d'accessibilité, caméra, connectivité, graphisme, localisation, vie privée, stockage et interface, réunis par un module `app` qui les liste.
Chaque dossier a son README.

## Comment c'est branché
```mermaid
flowchart TD
  L["libs.versions.toml"] --> APP["app : liste des exemples"]
  APP --> UI["samples/user-interface"]
  APP --> CON["samples/connectivity"]
  APP --> CAM["samples/camera"]
  SHA["shared"] --> CAM
```

## Essayer
Le README demande de cloner puis d'ouvrir le projet dans Android Studio et de lancer la configuration `app`.
```bash
./gradlew --init-script gradle/spotless-init.gradle.kts spotlessApply
```

## Coût et pièges
Gratuit, mais Android Studio est nécessaire.
Le code est simplifié à dessein.

## Ce que ce n'est pas
Ce n'est pas du code destiné à la production : le README renvoie vers Now In Android pour les bonnes pratiques.

## Alternatives
- Now In Android : cité dans le README pour voir les bonnes pratiques dans une application complète.

## Pour toi
À ignorer sauf si tu dois intégrer un modèle dans une application Android, car ce sont des exemples d'API et non d'inférence.

