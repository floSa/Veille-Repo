---
schema: 1
depot: material-components/material-components-android
source_readme_sha: d0232891135d3496
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# material-components/material-components-android

> **Composants Material Design** pour les vues Android, désormais en mode maintenance.

## Le problème
Reproduire Material Design à la main sur les vues Android est long et incohérent.

## Ce que ça fait vraiment
Fournit la bibliothèque de composants dans `lib/java`, construite avec Gradle.
Une application catalogue montre chaque composant, avec tests et documentation des thèmes.

## Comment c'est branché
```mermaid
flowchart TD
  GR["build.gradle"] --> LIB["lib/java"]
  LIB --> CAT["catalog/java"]
  TST["testing/java"] --> JT["lib/javatests"]
  TS["tests/javatests"] --> LIB
  DOC["docs/components"] --> LIB
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au guide de démarrage.

## Coût et pièges
Gratuit, Apache-2.0. Aucune nouvelle fonctionnalité prévue : migrer vers Jetpack Compose.

## Ce que ce n'est pas
Pas la bibliothèque Compose.
Pas un choix pour une nouvelle application.

## Alternatives
Compose Material 3 est recommandé par le README ; aucun dépôt n'est nommé.

## Pour toi
À ignorer, car c'est du développement Android, et en maintenance ; sans lien avec la data ou l'IA.

