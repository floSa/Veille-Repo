---
schema: 1
depot: edin45/simple_photogrammetry_gui
source_readme_sha: a8c449a171e2a26d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# edin45/simple_photogrammetry_gui

> **Interface de bureau** qui transforme un dossier de photos en maillage 3D texturé.

## Le problème
Enchaîner OpenMVS, COLMAP et le texturage en ligne de commande est complexe.
Installer les dépendances l'est aussi.

## Ce que ça fait vraiment
On choisit un dossier d'images et un dossier de sortie, puis on obtient `textured.obj`.
L'application Flutter enchaîne redimensionnement, reconstruction, décimation et texturage.
Paquets Windows, Linux AppImage et Nix, avec variante CUDA ou CPU.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> S["lib/scanningScreen"]
  S --> R["lib/runCommand.dart"]
  R --> RES["python/resizeImages"]
  RES --> O["openmvs"]
  O --> D["python/decimateMesh.py"]
  D --> T["texrecon"]
```

## Essayer
```sh
nix run .#cuda
nix run .#cpu
```

## Coût et pièges
Beaucoup d'espace disque en sortie. La variante CUDA exige un GPU Nvidia compatible CUDA 12.9 ; une variante CPU existe.
La compilation Linux Docker est expérimentale.

## Ce que ce n'est pas
Ce n'est pas un nouvel algorithme de reconstruction : c'est une interface sur des outils existants.
La build Nix est limitée à Linux x86-64.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : raccourci pour produire des maillages de test en vision 3D sans assembler la chaîne à la main.

