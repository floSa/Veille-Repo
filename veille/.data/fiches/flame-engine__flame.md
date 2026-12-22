---
schema: 1
depot: flame-engine/flame
source_readme_sha: 2697fc126e3e5bb5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# flame-engine/flame

> **Moteur de jeu** construit sur Flutter.

## Le problème
Flutter ne fournit ni boucle de jeu ni collisions ni sprites.

## Ce que ça fait vraiment
Apporte boucle de jeu, système de composants, effets, particules et collisions.
Gère gestes, images, animations et feuilles de sprites.
Des paquets passerelles ajoutent audio, physique, cartes Tiled, Rive ou Lottie.
Un paquet 3D expérimental existe.

## Comment c'est branché
```mermaid
flowchart TD
  core["packages/flame"] --> audio["flame_audio"]
  core --> phys["flame_forge2d"]
  core --> tiled["flame_tiled"]
  core --> ex["examples/"]
  core --> doc["doc/"]
  ci[".github/workflows"] --> core
```

## Essayer
Aucune commande dans le README : voir docs.flame-engine.org et les exemples en ligne.

## Coût et pièges
Gratuit, MIT. Flutter requis. La documentation de la branche principale devance celle de la version publiée.

## Ce que ce n'est pas
Pas un éditeur de jeu visuel.
La 3D reste expérimentale.

## Alternatives
- awesome-flame : liste de ressources, pas un moteur concurrent ; aucun autre moteur n'est cité.

## Pour toi
À ignorer : développement de jeux mobiles, sans lien avec la data ou l'IA.

