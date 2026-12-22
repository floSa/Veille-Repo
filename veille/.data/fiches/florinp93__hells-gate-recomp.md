---
schema: 1
depot: florinp93/hells-gate-recomp
source_readme_sha: 3e29820658117a04
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# florinp93/hells-gate-recomp

> **Portage PC de Dante's Inferno** par recompilation statique, pour qui possède le jeu Xbox 360.

## Le problème
Le jeu n'existe pas sur PC, et l'émulation est coûteuse.

## Ce que ça fait vraiment
L'exécutable PowerPC est traduit en C++ avec le SDK ReXGlue, puis compilé.
Un moteur de rendu Vulkan remplace Direct3D : toute résolution, ultralarge, jusqu'à 240 images par seconde.
Un installateur extrait ton ISO.

## Comment c'est branché
```mermaid
flowchart TD
  SE["setup.sh"] --> PA["patches"]
  PA --> CM["CMakeLists.txt"]
  CM --> M["main.cpp"]
  M --> D3["d3d_hooks.cpp"]
  D3 --> R["renderer.cpp"]
  R --> V["vulkan_device.cpp"]
  LL["launcher-linux/main.cpp"] --> M
```

## Essayer
```bash
git clone --depth 1 --recurse-submodules https://github.com/DiligentGraphics/DiligentCore.git thirdparty/diligent-core
./setup.sh
```

## Coût et pièges
Il faut ton propre ISO et un pilote Vulkan. Sous Linux x86-64, compilation ou Proton.
Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un produit officiel et aucun fichier du jeu n'est fourni.
La compilation openSUSE n'est pas testée de bout en bout.

## Alternatives
Aucune nommée comme remplacement.

## Pour toi
À ignorer, car c'est un portage de jeu sans lien avec la data.

