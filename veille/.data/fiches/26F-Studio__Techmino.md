---
schema: 1
depot: 26F-Studio/Techmino
source_readme_sha: e28926ce8a59e0b2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# 26F-Studio/Techmino

> **Jeu de blocs** en Lua réunissant de nombreuses règles modernes, pour les amateurs du genre.

## Le problème
Les règles modernes de jeux de blocs sont dispersées entre plusieurs jeux.

## Ce que ça fait vraiment
Jeu écrit sur LÖVE, avec de nombreux modes. Le code sépare le moteur `Zframework/`, les modes, leurs règles d'événements, les écrans et les langues. Des versions existent pour Android, Linux, Windows, macOS et iOS.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.lua"] --> ZF["Zframework/"]
  MAIN --> SCN["parts/scenes/"]
  SCN --> MODES["parts/modes/"]
  MODES --> EVT["parts/eventsets/"]
  SCN --> LANG["parts/language/"]
  ZF --> MED["media/"]
```

## Essayer
Aucune commande documentée ; télécharger la version de sa plateforme.

## Coût et pièges
Gratuit, dons possibles par PayPal. Le site officiel et le wiki sont en chantier.

## Ce que ce n'est pas
Pas un environnement d'apprentissage par renforcement prêt à l'emploi : aucune interface d'agent n'est annoncée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : c'est un jeu, sans API exploitable documentée pour des expériences d'IA.

