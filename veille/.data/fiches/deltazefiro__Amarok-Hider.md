---
schema: 1
depot: deltazefiro/Amarok-Hider
source_readme_sha: 61a342d3ee6ce6aa
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# deltazefiro/Amarok-Hider

> **Application Android qui masque fichiers et applications sans les chiffrer.**

## Le problème
Chiffrer de gros fichiers est lent quand on veut seulement les soustraire aux regards.

## Ce que ça fait vraiment
Elle masque les fichiers en altérant leur signature ou leurs permissions.
Elle cache les applications en les désactivant ou par hooks Xposed, avec Shizuku ou Dhizuku sans root.
Bouton panique, tuile de réglages, verrou et déguisement en calendrier complètent le tout.

## Comment c'est branché
```mermaid
flowchart TD
  BG["build.gradle"] --> AB["app/build.gradle"]
  GW["gradle/wrapper"] --> BG
  AB --> SRC["app/src"]
  PG["app/proguard-rules.pro"] --> SRC
  FL["fastlane/metadata"] -.-> SRC
```

## Essayer
Aucune commande documentée. Le README propose un téléchargement et une documentation externe.

## Coût et pièges
Gratuit ; certaines fonctions demandent root ou Shizuku.
Sauvegarder les données avant usage, le projet est fourni sans garantie.

## Ce que ce n'est pas
Pas un outil de chiffrement : les données restent lisibles pour qui cherche sérieusement. À ne pas utiliser pour des secrets.

## Alternatives
- aistra0528/Hail : référence principale pour le masquage d'applications.

## Pour toi
À ignorer côté travail, puisque masquer sans chiffrer ne protège aucune donnée sensible de projet.

