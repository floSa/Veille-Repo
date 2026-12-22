---
schema: 1
depot: Manic-EMU/ManicEMU
source_readme_sha: c1f57e1d9bf7c8f2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Manic-EMU/ManicEMU

> **Émulateur rétro multi-systèmes** pour iOS, destiné aux joueurs disposant de leurs sauvegardes.

## Le problème
Jouer à plusieurs consoles sur iPhone demande souvent une application par système.
Sauvegardes et manettes sont gérées différemment.

## Ce que ça fait vraiment
Il réunit consoles, arcade, ordinateurs et Java mobile autour de cœurs Libretro et dédiés.
Sauvegardes, triches, filtres, synchronisation iCloud, imports cloud et RetroAchievements.
Aucun jeu ni BIOS n'est fourni.

## Comment c'est branché
```mermaid
flowchart TD
  X["ManicEmu.xcodeproj"] --> A["ManicEmu"]
  X --> TV["ManicEmuTV"]
  A --> C["Cores"]
  A --> S["System.core"]
  G["GenSystemCore.sh"] --> S
  V["VerifyLFS.sh"] --> S
```

## Essayer
```sh
brew install git-lfs
git lfs install
git clone --recursive https://github.com/Manic-EMU/ManicEMU.git
```

## Coût et pièges
Compte Apple Developer et clés d'API tierces pour certaines fonctions à la compilation ; Xcode 26.
La compatibilité varie selon appareil, iOS et JIT. Achats intégrés mentionnés.

## Ce que ce n'est pas
Ce n'est pas une source de ROM.
Les builds App Store et sideload peuvent différer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : loisir de jeu, sans lien avec la data ou l'IA.

