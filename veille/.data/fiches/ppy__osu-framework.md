---
schema: 1
depot: ppy/osu-framework
source_readme_sha: d524e557ee384cda
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ppy/osu-framework

> **Moteur de jeu** C# conçu pour osu!, destiné aux développeurs de jeux .NET.

## Le problème
Un moteur minimal laisse réécrire l'interface de base, le rendu de texte, la saisie avancée et les outils de mesure de performance.

## Ce que ça fait vraiment
Fournit graphismes, entrées, audio et couche plateforme, avec éléments d'interface, chargement de polices et de textures et superpositions de performance. Des projets adaptent le cœur à iOS, Android et aux bibliothèques natives. Des tests visuels permettent de développer les composants isolément.

## Comment c'est branché
```mermaid
flowchart TD
  A["Game.cs"] --> B["Graphics"]
  A --> C["Input"]
  A --> D["Audio"]
  A --> E["Platform"]
  E --> F["osu.Framework.Android"]
  G["SourceGeneration"] --> B
  H["Tests/Visual"] --> A
```

## Essayer
Le README ne donne que l'analyse de code ; la compilation passe par l'IDE.
```bash
powershell ./InspectCode.ps1
InspectCode.sh
```

## Coût et pièges
SDK .NET 10 nécessaire, et `ffmpeg` installé sur le système sous Linux pour la vidéo. Visual Studio, Rider ou VS Code recommandés.

## Ce que ce n'est pas
Pas le jeu osu! lui-même, et pas un moteur généraliste avec éditeur graphique. Le README décrit surtout le travail sur le framework ; son usage est renvoyé au wiki et aux modèles de projet.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : c'est un moteur de jeu C#, loin de la data et du MLOps.

