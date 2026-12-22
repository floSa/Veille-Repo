---
schema: 1
depot: element-hq/element-x-android
source_readme_sha: 066dcc645adb5761
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# element-hq/element-x-android

> **Client Matrix Android** nouvelle génération d'Element, réécrit sur le SDK Matrix Rust.

## Le problème
L'ancien client Element devait être remplacé par une base plus récente et partagée.

## Ce que ça fait vraiment
Interface Jetpack Compose, navigation Appyx, Android 7 et plus.
Les features (messages, connexion, vérification, réglages) s'appuient sur `libraries/matrix`.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> N["appnav"]
  N --> M["features/messages"]
  N --> L["features/login"]
  M --> X["libraries/matrix"]
  L --> X
  P["libraries/push"] --> X
```

## Essayer
Aucune commande documentée : cloner, ouvrir dans Android Studio et choisir la configuration `app`.

## Coût et pièges
Il faut un compte sur un serveur Matrix.
AGPL-3.0 ; le FFI Rust est annoncé comme expérimental.

## Ce que ce n'est pas
Ce n'est pas un serveur Matrix.

## Alternatives
Element Classic, ancien client que le README déconseille aux nouveaux utilisateurs.

## Pour toi
À ignorer sauf si ton équipe utilise Matrix : client de messagerie, hors data et IA.

