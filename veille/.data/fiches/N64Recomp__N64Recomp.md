---
schema: 1
depot: N64Recomp/N64Recomp
source_readme_sha: 001ef14790d6bd3d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# N64Recomp/N64Recomp

> **Recompilateur statique qui transforme des binaires Nintendo 64 en code C portable.**

## Le problème
Porter un jeu N64 passe d'ordinaire par un émulateur ou une décompilation complète, lente et laborieuse.

## Ce que ça fait vraiment
À partir d'un fichier toml et d'un elf, découpe le binaire en fonctions et traduit chaque instruction MIPS littéralement en C. Gère les overlays relogeables, un mode à fichier unique pour les correctifs, et des outils annexes pour le microcode RSP et les mods.

## Comment c'est branché
```mermaid
flowchart TD
  toml["src/config.cpp"] --> main["src/main.cpp"]
  elf["src/elf.cpp"] --> main
  main --> ana["src/analysis.cpp"]
  ana --> rec["src/recompilation.cpp"]
  rec --> ops["src/operations.cpp"]
  ops --> cgen["src/cgenerator.cpp"]
  rsp["rsp_recomp.cpp"] --> cgen
```

## Essayer
```bash
git clone --recurse-submodules
git submodule update --init --recursive
cmake --build .
```
La commande de clonage est citée sans URL dans le README.

## Coût et pièges
CMake 3.20 et compilateur C++20. Il faut un elf avec symboles, donc un travail préalable de désassemblage, et un runtime tel que N64ModernRuntime pour exécuter la sortie.

## Ce que ce n'est pas
Ni un émulateur ni un portage prêt à jouer. Les options ne sont pas documentées et certaines optimisations gcc modernes peuvent le mettre en défaut.

## Alternatives
- jamulator : recompilation statique pour les binaires NES, citée.

## Pour toi
À ignorer : belle technique de compilation, mais sans usage pour la data ou le MLOps.

