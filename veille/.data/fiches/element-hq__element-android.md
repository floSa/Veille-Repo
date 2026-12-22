---
schema: 1
depot: element-hq/element-android
source_readme_sha: c5df27a521a94a55
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# element-hq/element-android

> **Ancien client de messagerie Matrix pour Android**, désormais limité aux correctifs de sécurité.

## Le problème
Accéder depuis un téléphone à un serveur Matrix demande un client compatible.

## Ce que ça fait vraiment
Client Android écrit en Kotlin, à partir d'Android 5.
Partage le dépôt avec le SDK Matrix, recopié à chaque version dans un dépôt dédié.
Distribué par Google Play, F-Droid ou APK de développement.

## Comment c'est branché
```mermaid
flowchart TD
  VA["vector-app/"] --> V["vector/src/"]
  VC["vector-config/"] --> V
  V --> SDK["matrix-sdk-android"]
  V --> FLOW["matrix-sdk-android-flow"]
  FLOW --> SDK
  V --> UI["library/ui-styles"]
  FL["fastlane/"] --> VA
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit ; compte sur un serveur Matrix nécessaire. Licence AGPL-3.0, et plus de 2 000 tickets ouverts.

## Ce que ce n'est pas
Pas le client recommandé : Element X le remplace, et aucune nouveauté n'est prévue ici.

## Alternatives
- element-hq (Element X) : client de nouvelle génération, recommandé par le README.
- matrix-org/matrix-android-sdk2 : le SDK seul pour votre propre application.

## Pour toi
À ignorer : produit en fin de vie, et pour notifier depuis un pipeline il vaut mieux passer par l'API Matrix.

