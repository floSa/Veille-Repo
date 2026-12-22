---
schema: 1
depot: libnoname/noname
source_readme_sha: 7c6547a86c8d308d
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# libnoname/noname

> **Jeu de cartes** inspiré du genre « Sanguosha », jouable au navigateur, mobile ou bureau, en chinois.

## Le problème
Jouer à ce type de jeu avec des règles extensibles suppose un moteur ouvert que les joueurs peuvent modifier.

## Ce que ça fait vraiment
Cœur du jeu dans `apps/core`, empaqueté pour mobile et bureau.
Extensions de personnages et de règles, avec un modèle fourni.
Un paquet serveur est inclus.

## Comment c'est branché
```mermaid
flowchart TD
  mob["apps/mobile"] --> core["apps/core"]
  elec["apps/electron"] --> core
  core --> fs["packages/fs"]
  core --> jit["packages/jit"]
  srv["packages/server"] --> core
  build["scripts/build.ts"] --> core
```

## Essayer
```bash
pnpm install
pnpm dev
```

## Coût et pièges
Node 20.19 ou 22.12 minimum, pnpm 9 ; Firefox non pris en charge. Les auteurs demandent de ne pas en faire d'usage commercial.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu générique.
La documentation et l'interface sont en chinois.

## Alternatives
Aucune retenue : le README ne cite qu'un fork qu'il critique.

## Pour toi
À ignorer : jeu de loisir sans apport pour un travail data ou IA.

