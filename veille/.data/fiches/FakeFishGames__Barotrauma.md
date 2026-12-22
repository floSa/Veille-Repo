---
schema: 1
depot: FakeFishGames/Barotrauma
source_readme_sha: ecce043e37bde644
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# FakeFishGames/Barotrauma

> **Code source d'un jeu** de survie en sous-marin, pour les moddeurs et contributeurs C#.

## Le problème
Modder un jeu en profondeur est difficile quand son code n'est pas consultable.

## Ce que ça fait vraiment
Publie le code C# du jeu : logique commune, client et serveur dédié.
Embarque les bibliothèques de rendu, Steam, audio, vidéo et polices.
Les scripts de Deploy et BuildScripts servent à publier sur Steam.

## Comment c'est branché
```mermaid
flowchart TD
  SHARED["BarotraumaShared"] --> CLIENT["BarotraumaClient"]
  SHARED --> SERVER["BarotraumaServer"]
  TEST["BarotraumaTest"] --> SHARED
  CLIENT --> MONO["MonoGame.Framework"]
  CLIENT --> STEAM["Facepunch.Steamworks"]
  CLIENT --> OPUS["Concentus"]
```

## Essayer
Aucune commande documentée : le README cite Visual Studio (Windows, macOS) ou le SDK .NET 8 (Linux).

## Coût et pièges
Besoin de C# 10 et .NET. Le README demande de lire l'EULA avant de télécharger les sources : aucune licence libre n'est déclarée.

## Ce que ce n'est pas
Pas un projet open source au sens usuel : les droits de réutilisation dépendent de l'EULA.
Pas une bibliothèque de moteur de jeu réutilisable telle quelle.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : jeu vidéo en C# sous EULA, sans apport pour un travail data, IA ou MLOps.

