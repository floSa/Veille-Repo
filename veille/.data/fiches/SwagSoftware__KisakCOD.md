---
schema: 1
depot: SwagSoftware/KisakCOD
source_readme_sha: 064112d2373e9ebc
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: payant
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# SwagSoftware/KisakCOD

> **Réimplémentation compilable de Call of Duty 4, pour moddeurs et passionnés du jeu.**

## Le problème
Le code de Call of Duty 4 est fermé, ce qui limite les mods profonds.
Les bogues du jeu ne sont plus corrigés à la source.

## Ce que ça fait vraiment
Génère des solutions Visual Studio pour le solo, le multijoueur et le serveur dédié.
Utilise les fichiers du jeu d'origine copiés à côté des binaires.
L'auteur tient un blog de développement.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  GEN["generate-project.bat"] --> SP["build-sp"]
  GEN --> MP["build-mp"]
  GEN --> DEDI["build-dedi"]
  SP --> BIN["bin - fichiers du jeu"]
  MP --> BIN
  DEPS["deps - DLL binkw32, mss, steam"] --> BIN
```

## Essayer
```bash
generate-project.bat
```
Ouvrir ensuite les `.sln` générés et lancer depuis Visual Studio.

## Coût et pièges
Windows, Visual Studio 2022, CMake 3.16, DirectX SDK 2010 et une copie Steam payante du jeu.
Des failles d'exploitation sont possibles en ligne ; le README conseille un bac à sable.

## Ce que ce n'est pas
Pas un jeu gratuit : les données d'origine sont nécessaires.
Pas un portage multiplateforme.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est de la rétro-ingénierie de jeu en C++, sans lien avec tes sujets.

