---
schema: 1
depot: bevyengine/bevy
source_readme_sha: dd2327c348fe01e6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# bevyengine/bevy

> **Un moteur de jeu en Rust, organisé autour d'entités, composants et systèmes.**

## Le problème
Construire rendu, entrées, ressources et ordonnancement pour un jeu est considérable.

## Ce que ça fait vraiment
On configure une application avec des extensions et des systèmes.
L'ordonnanceur les exécute sur un monde ECS, en parallèle quand c'est possible.
Les données sont extraites vers un moteur de rendu 2D et 3D, avec interface, texte, audio et animation.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app.rs"] --> SCH["schedule.rs"]
  SCH --> SYS["system.rs"]
  SYS --> W["ECS World"]
  AS["Asset Server"] --> W
  W --> EX["bevy_extract"]
  EX --> PC["pipeline_cache.rs"]
```

## Essayer
```bash
git checkout latest
cargo run --example breakout
```

## Coût et pièges
Gratuit. Il faut une version de Rust très récente, et les compilations rapides demandent un réglage.
Une version avec changements cassants sort environ tous les trois mois.

## Ce que ce n'est pas
Pas un moteur avec éditeur mûr : le README signale des fonctions manquantes et une documentation mince.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : développement de jeux en Rust, sans lien avec la data ou le MLOps hors simulation spécifique.

