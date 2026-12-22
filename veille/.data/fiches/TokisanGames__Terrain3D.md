---
schema: 1
depot: TokisanGames/Terrain3D
source_readme_sha: 7363c83730920dc7
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# TokisanGames/Terrain3D

> **Système de terrain éditable** pour Godot 4, destiné aux créateurs de jeux.

## Le problème
Godot 4 n'offre pas d'outil intégré adapté aux grands terrains sculptables.

## Ce que ça fait vraiment
GDExtension C++ : régions jusqu'à 65,5 km de côté, 32 textures, niveaux de détail, végétation instanciée, sculpture et peinture, import de cartes de hauteur.

## Comment c'est branché
```mermaid
flowchart TD
  GE["terrain.gdextension"] --> R["register_types.cpp"]
  R --> T["terrain_3d.cpp"]
  T --> DA["terrain_3d_data.cpp"]
  T --> M["terrain_3d_mesher.cpp"]
  T --> I["terrain_3d_instancer.cpp"]
  M --> S["main.glsl"]
  UI["ui.gd"] --> T
```

## Essayer
Aucune commande documentée : suivre les instructions d'installation de la documentation.

## Coût et pièges
Gratuit, fonctionne avec les versions officielles de Godot 4.

## Ce que ce n'est pas
Pas un générateur de mondes ni un outil hors Godot.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : jeu vidéo ; à retenir seulement pour simuler un environnement 3D dans Godot.

