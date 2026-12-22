---
schema: 1
depot: dolphin-emu/dolphin
source_readme_sha: 864cb35523f8f518
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# dolphin-emu/dolphin

> **Émulateur GameCube et Wii** pour Windows, Linux, macOS et Android.

## Le problème
Les jeux de ces consoles ne tournent pas sur PC sans émuler leur matériel.

## Ce que ça fait vraiment
Il exécute le code PowerPC par interpréteur ou compilation à la volée.
Il traduit les commandes graphiques vers Vulkan, OpenGL, Direct3D ou Metal.
`dolphin-tool` convertit, vérifie et extrait des images disque.

## Comment c'est branché
```mermaid
flowchart TD
  QT["DolphinQt/Main.cpp"] --> BM["BootManager.cpp"]
  BM --> CORE["Core.cpp"]
  CORE --> SYS["System.cpp"]
  SYS --> PPC["PowerPC.cpp"]
  SYS --> FIFO["Fifo.cpp"]
  FIFO --> VK["VKMain.cpp"]
```

## Essayer
```bash
git submodule update --init --recursive
```

## Coût et pièges
Gratuit. Il faut un CPU moderne et une carte Direct3D 11.1 ou OpenGL 3.3. Le README annonce GPLv2+.

## Ce que ce n'est pas
Il ne fournit aucun jeu.
Ce n'est pas un outil hors du domaine vidéoludique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : émulateur de console sans usage data, IA ou MLOps.

