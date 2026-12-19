---
schema: 1
depot: Fable2Recomp/Fable-Return-to-Albion
source_readme_sha: 4cf3d9b2d6610d8e
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Fable2Recomp/Fable-Return-to-Albion

> Remake natif de Fable II et III par recompilation statique du code Xbox 360, sous Godot.

## Le problème
Les jeux Fable II et III n'existent pas nativement sur PC moderne, Mac ou Android.

## Ce que ça fait vraiment
Un lanceur prend ton ISO et ta mise à jour, recompile le code PowerPC en natif avec le SDK ReXGlue, puis l'exécute avec un rendu Godot. Multijoueur via RexNet en Rust, système de mods, Windows, Linux, macOS Apple Silicon et Android.

## Comment c'est branché
Mermaid d'après le diagramme fourni, simplifié.

```mermaid
flowchart LR
    I["ISO et Title Update"] --> W["Assistant du lanceur"]
    W --> C["Recompilateur ReXGlue"]
    C --> Z["Zig Clang"]
    Z --> N["librefii_generated"]
    N <--> G["Godot 4.7.1 .NET"]
    R["RexNet"] <--> G
```

## Essayer
```bash
git clone --recursive https://github.com/Fable2Recomp/Fable-Return-to-Albion.git
cd Fable-Return-to-Albion
cmake --preset linux-amd64-debug-netplay
cmake --build --preset linux-amd64-debug-netplay
```

## Coût et pièges
Il faut posséder une copie légitime du jeu. Compilation longue (environ 20 min sur téléphone récent). Build : Clang 20, CMake, .NET, Rust. Licence présente mais non identifiée ; le README annonce MIT et GPL-2.0 pour une partie.

## Ce que ce n'est pas
Pas un émulateur, et aucun asset du jeu n'est distribué. Zone juridique sensible : jeu propriétaire.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : jeu vidéo sans rapport avec data, IA ou MLOps.

