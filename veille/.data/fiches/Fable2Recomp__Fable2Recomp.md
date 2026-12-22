---
schema: 1
depot: Fable2Recomp/Fable2Recomp
source_readme_sha: 101df5ec6e05f68c
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Fable2Recomp/Fable2Recomp

> **Recompilation statique** en cours pour porter le jeu Fable 2 vers Windows et Linux.

## Le problème
Fable 2 est resté sur Xbox 360 : y jouer sur PC passe par un émulateur.

## Ce que ça fait vraiment
Il génère du code C++ à partir du binaire du jeu avec le SDK ReXGlue, sur la version GOTY TU1. La haute résolution et les fréquences d'images élevées sont annoncées comme des plans, pas comme acquis.

## Comment c'est branché
```mermaid
flowchart TD
  toml["refii.toml"] --> extract["src/extractor"]
  extract --> code["Fable2/src"]
  code --> runtime["src/runtime"]
  shader["src/shader"] --> runtime
  runtime --> godot["Godot/src"]
```

## Essayer
```bash
git clone --recursive https://github.com/Fable2Recomp/Fable2Recomp.git
cd Fable2Recomp
rexglue codegen Fable-2_config.toml
cmake --preset <platform>
cmake --build out/build/<platform>
```

## Coût et pièges
Il faut les fichiers du jeu, le SDK ReXGlue, Clang 20, CMake, Ninja et vcpkg.

## Ce que ce n'est pas
Ce n'est pas un portage terminé, et le jeu n'est pas fourni.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : projet de rétro-ingénierie de jeu, inachevé et hors champ data.

