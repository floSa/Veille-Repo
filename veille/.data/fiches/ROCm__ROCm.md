---
schema: 1
depot: ROCm/ROCm
source_readme_sha: 9a994e5acede9dc1
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé]
verdict: ignorer
---

# ROCm/ROCm

> **Dépôt chapeau de la pile de calcul GPU d'AMD**, aujourd'hui archivé au profit de TheRock.

## Le problème
Calculer sur GPU AMD exige pilotes, compilateurs, bibliothèques et outils aux versions cohérentes.

## Ce que ça fait vraiment
Rassemble le manifeste des composants (`default.xml`), des scripts de build et les sources de documentation.
La pile ROCm couvre HIP, OpenMP, OpenCL, bibliothèques mathématiques, communication et profilage.
Elle s'intègre avec PyTorch, TensorFlow et JAX.

## Comment c'est branché
```mermaid
flowchart TD
  XML["default.xml"] --> AZ["Azure DevOps Pipelines"]
  AZ --> BLD["tools/rocm-build"]
  BLD --> CM["CMake Modules"]
  AZ --> TAG["tools/autotag"]
  TAG --> LOG["CHANGELOG.md"]
  DOCS["docs"] --> SPH["Sphinx Build"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie au guide d'installation de ROCm et aux pages PyTorch et JAX.

## Coût et pièges
Gratuit (MIT). Un GPU AMD compatible est nécessaire. Ce dépôt ne doit plus servir pour les issues ni les discussions.

## Ce que ce n'est pas
Ce n'est pas le code de la pile : celui-ci est réparti dans d'autres dépôts.
Ce n'est plus le point d'entrée actif.

## Alternatives
- ROCm/TheRock : le successeur désigné par le README.

## Pour toi
Ignorer ce dépôt parce qu'il est archivé ; si tu as un GPU AMD, suis ROCm/TheRock et la documentation.

