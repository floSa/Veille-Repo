---
schema: 1
depot: kitao/pyxel
source_readme_sha: e214b717ea1c851e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# kitao/pyxel

> **Moteur de jeu rétro** pour Python, avec éditeurs intégrés, pour développeurs amateurs de pixel art.

## Le problème
Faire un petit jeu rétro oblige à assembler graphismes, son, tuiles et éditeurs soi-même.

## Ce que ça fait vraiment
Le cœur est écrit en Rust (graphismes, audio, 3D « cube », plateforme SDL2). Il est exposé à Python par une couche de liaison.
Le paquet Python fournit un éditeur d'images, de tuiles et de sons, ainsi que des exemples.
Une version WebAssembly permet de faire tourner le tout dans le navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  PL["pyxel-core/src/platform/sdl2"] --> PC["pyxel-core/src/pyxel.rs"]
  PC --> GR["graphics.rs"]
  PC --> AU["audio.rs"]
  PB["pyxel-binding/src/lib.rs"] --> PC
  PI["python/pyxel/__init__.py"] --> PB
  ED["python/pyxel/editor"] --> PI
  WA["wasm/pyxel.js"] --> PI
```

## Essayer
Aucune commande documentée dans l'extrait de README fourni ; il renvoie au site du projet.

## Coût et pièges
Gratuit, sans clé ni compte. Licence non identifiée par GitHub : la lire avant réutilisation.

## Ce que ce n'est pas
Pas un moteur généraliste : il vise l'esthétique rétro.
L'extrait de README ne contient que des images, l'installation n'y est pas décrite.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data ou le MLOps, car c'est un outil de création de jeux ; utile seulement pour un projet ludique ou pédagogique en Python.

