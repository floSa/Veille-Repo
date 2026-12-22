---
schema: 1
depot: LiberNT/LiberNT
source_readme_sha: c027a0ab2b4d238f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# LiberNT/LiberNT

> **Système d'exploitation libre** d'architecture NT visant la compatibilité Windows 11, en développement.

## Le problème
Il n'existe pas d'implémentation libre et moderne de l'architecture NT pour les plateformes actuelles.

## Ce que ça fait vraiment
Noyau, pilotes et DLL pour amd64, arm64 et riscv64, démarrage UEFI, programme d'installation, image disque préinstallée. Compilation configurable par menu.

## Comment c'est branché
```mermaid
flowchart TD
  CF["configure.sh"] --> SDK["sdk/"]
  SDK --> N["ntos/"]
  B["bootloader/"] --> N
  N --> H["hal/"]
  N --> DR["drivers/"]
  S["subsystems/"] --> DLL["dll/"]
  DLL --> BA["base/"]
```

## Essayer
```sh
git clone https://github.com/LiberNT/LiberNT.git
cd LiberNT
./configure.sh
cd output-Clang-amd64-debug
ninja liberntimg
```

## Coût et pièges
Il faut la chaîne RosBE, CMake et Ninja. Les builds publiés sont des préversions de débogage : utiliser une machine virtuelle. Écrire l'image ou installer efface des disques.

## Ce que ce n'est pas
Pas un remplaçant de Windows utilisable au quotidien. Le code est écrit avec aide d'IA et relu par des humains, d'après le projet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : projet système de long terme ; seule sa méthode de validation du code assisté par IA mérite un regard.

