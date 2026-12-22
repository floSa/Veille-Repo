---
schema: 1
depot: gcc-mirror/gcc
source_readme_sha: 49306c701a64d02d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# gcc-mirror/gcc

> **Miroir de la collection de compilateurs GNU**, pour plusieurs langages et architectures.

## Le problème
Sans compilateur libre multi-architecture, le code C, C++ ou Fortran dépendrait d'outils propriétaires.

## Ce que ça fait vraiment
Contient les frontaux de langages, les cibles matérielles et les bibliothèques d'exécution.
On y trouve libstdc++, libgomp pour OpenMP, libgfortran et libgo.
Une suite de tests accompagne le compilateur.
L'installation est décrite dans le dossier INSTALL et la documentation dans gcc/doc.

## Comment c'est branché
```mermaid
flowchart TD
  conf["configure et Makefile.def"] --> cfg["gcc/config/"]
  front["frontaux gcc/ada, gcc/rust"] --> cfg
  cfg --> libgcc["libgcc/"]
  libgcc --> cxx["libstdc++-v3/"]
  libgcc --> gomp["libgomp/"]
  test["gcc/testsuite/"] --> front
```

## Essayer
Aucune commande documentée dans le README : voir le dossier INSTALL.

## Coût et pièges
Gratuit ; certaines bibliothèques et manuels ont des conditions différentes, fichier par fichier.
Construire GCC depuis les sources est long ; les paquets de la distribution suffisent presque toujours.

## Ce que ce n'est pas
Un miroir : les bugs se signalent sur gcc.gnu.org.
Pas un projet à découvrir pour un usage courant.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer comme dépôt à suivre : on utilise GCC via les paquets système, sans besoin de ses sources.

