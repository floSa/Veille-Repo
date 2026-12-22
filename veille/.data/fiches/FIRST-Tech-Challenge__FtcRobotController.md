---
schema: 1
depot: FIRST-Tech-Challenge/FtcRobotController
source_readme_sha: bcf28616bc81e5f8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# FIRST-Tech-Challenge/FtcRobotController

> **SDK Android** officiel pour piloter les robots de la compétition FIRST Tech Challenge.

## Le problème
Les équipes ont besoin d'une application commune pour commander leur robot pendant la saison.

## Ce que ça fait vraiment
Les équipes écrivent des OpModes en Java dans `TeamCode`, à partir d'exemples fournis.
Un processeur d'annotations les enregistre pour l'application du contrôleur.
Blocks et OnBot Java permettent de programmer sans Android Studio ; des fonctions de vision comme AprilTag sont incluses.

## Comment c'est branché
```mermaid
flowchart TD
  samples["external/samples"] --> team["TeamCode"]
  team --> ann["OpModeAnnotationProcessor.jar"]
  act["FtcRobotControllerActivity.java"] --> reg["FtcOpModeRegister.java"]
  reg --> team
  build["build.gradle"] --> dep["build.dependencies.gradle"]
```

## Essayer
Aucune commande écrite : cloner le dépôt puis l'importer dans Android Studio.

## Coût et pièges
Gratuit, mais le robot et le matériel de contrôle sont à acquérir. Android Studio Narwhal 3 minimum.
La version 12.0 casse les anciens OpModes AprilTag.

## Ce que ce n'est pas
Ce n'est pas un framework robotique généraliste : il est lié à la saison en cours.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer hors participation à la compétition.

