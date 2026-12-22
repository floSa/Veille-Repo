---
schema: 1
depot: endless-sky/endless-sky
source_readme_sha: 190cf9d7b8eabfd2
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

# endless-sky/endless-sky

> **Jeu d'exploration et de commerce spatial en bac à sable, en 2D, écrit en C++.**

## Le problème
Aucun problème professionnel : il s'agit d'un jeu, dans la lignée d'Elite et d'Escape Velocity.

## Ce que ça fait vraiment
Permet de commercer, transporter des passagers, faire des missions et améliorer son vaisseau.
Propose une trame principale et des missions secondaires au choix du joueur.
L'univers est décrit dans des fichiers texte que lit le moteur C++.

## Comment c'est branché
```mermaid
flowchart TD
  DATA["data"] --> SRC["source"]
  SRC --> SHD["source/shader"]
  SRC --> AUD["source/audio"]
  SHD --> GLS["shaders"]
  CM["CMakeLists.txt"] --> SRC
  TST["tests"] --> SRC
```

## Essayer
Aucune commande documentée dans le README : téléchargement via GitHub, Steam, GOG ou Flathub.

## Coût et pièges
Gratuit ; code sous GPL-3.0, graphismes sous domaine public ou licences Creative Commons.
OpenGL 3 recommandé, 750 Mo de RAM au minimum.

## Ce que ce n'est pas
Pas un moteur de jeu générique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer côté métier : un jeu, éventuellement un exemple de contenu piloté par fichiers de données.

