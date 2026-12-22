---
schema: 1
depot: nesbox/TIC-80
source_readme_sha: 648af9d0b836531a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nesbox/TIC-80

> **Ordinateur de fantaisie** pour créer, jouer et partager de petits jeux rétro, avec éditeurs intégrés.

## Le problème
Faire un petit jeu demande d'assembler éditeur de code, outil de sprites, sons et export pour chaque plateforme.
Sans contraintes fixées, un projet amateur s'étale facilement.

## Ce que ça fait vraiment
Intègre éditeurs de code, sprites, cartes, effets sonores, musique et une console, sous contraintes fixes (240x136, 16 couleurs, 4 canaux).
Les jeux sont des cartouches exécutables sur les plateformes populaires.
Plusieurs langages : Lua, Javascript, Python, Ruby, Wren, Fennel, Janet et d'autres.
Jusqu'à quatre manettes, clavier et souris.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/system/sdl/main.c"] --> D["src/studio/studio.c"]
  D --> E["src/studio/editors/code/code.c"]
  D --> H["src/core/core.c"]
  H --> K["src/tic.c"]
  K --> L["src/cart.c"]
  H --> M["src/api/lua.c"]
```

## Essayer
```bash
git clone --recursive https://github.com/nesbox/TIC-80 && cd TIC-80/build
cmake -DBUILD_WITH_ALL=On .. && cmake --build . --parallel
```
Des binaires sont aussi disponibles sur la page Releases.

## Coût et pièges
Gratuit ; la version Pro est vendue sur itch.io mais se compile aussi depuis les sources.
La compilation demande CMake, Ruby et des bibliothèques système qui varient selon la distribution.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu généraliste : résolution, palette et audio sont volontairement bridés.
Les builds Linux arm64 et iOS sont non officiels.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer pour un profil data ou IA : bac à sable créatif et pédagogique, sans lien avec les modèles ou les données.

