---
schema: 1
depot: C7-Game/Prototype
source_readme_sha: 7b30e0466fcac63f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# C7-Game/Prototype

> **Réinterprétation libre** de Civilization III sous Godot, pour joueurs et moddeurs.

## Le problème
Civilization III impose des limites arbitraires et des fonctions cassées.
Le moddre et le faire tourner sur des plateformes récentes reste difficile.

## Ce que ça fait vraiment
OpenCiv3 est un jeu 4X écrit en C# sur Godot, avec un moteur de règles séparé et des comportements en Lua.
Il lit les fichiers BIQ et SAV de Civ3 et convertit ses images.
Il est jouable de façon rudimentaire, avec des mécaniques et du contenu de fin de partie manquants.

## Comment c'est branché
```mermaid
flowchart TD
  C7["C7"] --> ENG["C7Engine"]
  ENG --> GD["C7GameData"]
  ENG --> AI["C7Engine/AI"]
  ENG --> Q3["QueryCiv3"]
  Q3 --> BLA["Blast"]
  C7 --> CVM["ConvertCiv3Media"]
  TST["EngineTests"] --> ENG
```

## Essayer
Aucune commande documentée : télécharger la version stable sur la page des releases.

## Coût et pièges
Windows, Linux ou macOS 64 bits, environ 200 à 300 Mo.
Une copie de Civilization III Complete est recommandée ; sans elle, graphismes provisoires.

## Ce que ce n'est pas
Ce n'est pas un jeu fini : il est en pré-alpha.
Il n'est ni affilié ni approuvé par Firaxis ou Take-Two.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet de jeu en pré-alpha, sans lien avec la data ou le MLOps.

