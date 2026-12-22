---
schema: 1
depot: Crementif/BotW-BetterVR
source_readme_sha: f7f30a48367309af
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [GPU, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Crementif/BotW-BetterVR

> **Mod VR** de Zelda Breath of the Wild pour l'émulateur Cemu sur PC Windows.

## Le problème
Le jeu n'a pas de mode VR sur PC avec casque et contrôleurs de mouvement.

## Ce que ça fait vraiment
Il ajoute un rendu stéréo à six degrés de liberté, les mains et les armes au geste.
Une couche Vulkan intercepte l'image de Cemu et la transmet à D3D12 pour OpenXR.
Des patchs assembleur PowerPC modifient le jeu sans toucher aux données.

## Comment c'est branché
```mermaid
flowchart TD
  H["cemu_host.cpp"] --> V["vulkan_device.cpp"]
  V --> R["renderer.cpp"]
  R --> X["openxr.cpp"]
  P["patch asm"] --> G["game.cpp"]
  G --> S["stereo_view.cpp"]
  S --> R
  T["tracking.cpp"] --> C["controls.cpp"]
```

## Essayer
Installation sans commande : placer `BetterVR_Launcher.exe` à côté de `Cemu.exe`. Pour compiler :
```bash
vcpkg install openxr-loader:x64-windows-static-md glm:x64-windows-static-md vulkan-headers:x64-windows-static-md imgui:x64-windows-static-md
```

## Coût et pièges
Copie légale du jeu Wii U, casque OpenXR, processeur rapide en monothread et Cemu 2.6 à 60 FPS. Windows uniquement ; FPS++ obligatoire sous peine de plantage.

## Ce que ce n'est pas
Ne fournit ni jeu ni émulateur. Des défauts subsistent (écran noir après menus, échelles) et il ne tourne pas sous Linux.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Loisir VR ; seul l'intérêt technique du hook graphique pourrait t'attirer, rien pour la data ou l'IA.

