---
schema: 1
depot: ShizCalev/MGSHDFix
source_readme_sha: c2b9c25275130e1d
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ShizCalev/MGSHDFix

> **Correctif non officiel** de la Metal Gear Solid Master Collection, pour les joueurs sur PC.

## Le problème
La collection a des défauts d'affichage, d'effets et de gameplay hérités du portage.
Elle gère mal les résolutions larges.

## Ce que ça fait vraiment
Ce mod ASI en C++ ajoute résolutions personnalisées, ultralarge, SMAA et prise en charge de la DualShock.
Il corrige une longue liste de bugs de MG1, MG2, MGS2 et MGS3 et restaure des effets de la version PS2.
Un outil de configuration séparé édite les réglages.

## Comment c'est branché
```mermaid
flowchart TD
  CT["ConfigTool/main.cpp"] --> CFG["config.cpp"]
  DLL["src/dllmain.cpp"] --> CFG
  DLL --> D3D["d3d11_api.cpp"]
  DLL --> GF["game_funcs.cpp"]
  D3D --> RES["resolution_scaling_fixes.cpp"]
  D3D --> SMA["mgs_smaa.cpp"]
  GF --> MG2["mg2_doors.cpp"]
```

## Essayer
Extraire l'archive de la dernière version dans le dossier du jeu, puis lancer le Config Tool. Sur Steam Deck ou Linux, option de lancement :
```bash
WINEDLLOVERRIDES="wininet,winhttp=n,b" %command%
```

## Coût et pièges
Gratuit, mais il faut posséder le jeu. Sous Linux, ProtonTricks est nécessaire pour le Config Tool.
Les sites tiers au nom proche ne sont pas officiels.

## Ce que ce n'est pas
Ce n'est pas un produit de Konami.
L'option HUD 16:9 reste expérimentale et cause des défauts visuels.

## Alternatives
- MGSM2Fix : pour MGS1 et le contenu bonus.
- MGSPatriotFix : pour MGS4 et Peace Walker.
- MGSDeltaFix : pour Metal Gear Solid Delta.

## Pour toi
À ignorer côté métier, car c'est un mod de jeu vidéo sans lien avec la data ou l'IA.

