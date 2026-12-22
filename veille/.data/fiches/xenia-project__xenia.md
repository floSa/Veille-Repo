---
schema: 1
depot: xenia-project/xenia
source_readme_sha: 05e5df84f1d7765e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# xenia-project/xenia

> **Émulateur expérimental** de Xbox 360, pour la recherche et les passionnés d'émulation.

## Le problème
Les jeux et logiciels Xbox 360 ne tournent que sur la console d'origine.
Étudier cette plateforme sans émulateur est difficile.

## Ce que ça fait vraiment
Émule la Xbox 360 à partir d'une rétro-ingénierie de matériel acheté légalement.
Le README dit : pas mal de jeux tournent, pas mal ne tournent pas.
Le code vit dans src/xenia, compilé via le script xb et premake5.
Des outils aident à déboguer le GPU et les shaders.

## Comment c'est branché
```mermaid
flowchart TD
  XB["xb, xb.bat, xb.ps1"] --> PM["premake5.lua"]
  PM --> X["src/xenia"]
  TP["third_party"] --> X
  SP["tools/shader-playground"] --> X
  GD["tools/gpu-trace-diff"] --> X
  DC["docs/cpu.md et gpu.md"] --> X
```

## Essayer
Aucune commande dans le README : il renvoie à la page Quickstart et à building.md.

## Coût et pièges
Gratuit. Compatibilité inégale : vérifier la liste des jeux avant d'espérer quoi que ce soit.
Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un produit fini ni un moyen de jouer à tout le catalogue.
Le projet exclut explicitement tout usage illégal.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : sujet d'émulation système, intéressant techniquement mais hors profil data et MLOps.

