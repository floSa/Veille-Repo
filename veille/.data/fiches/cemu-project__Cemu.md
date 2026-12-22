---
schema: 1
depot: cemu-project/Cemu
source_readme_sha: ba008e510be40b71
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# cemu-project/Cemu

> **Émulateur Wii U en C++**, pour jouer aux jeux et homebrews sur Windows, Linux et macOS.

## Le problème
Les jeux Wii U restent liés à une console qui n'est plus produite.

## Ce que ça fait vraiment
Le cœur d'émulation est dans `src/Cafe`, l'interface dans `src/gui`, les manettes dans `src/input`.
Des profils par jeu sont chargés depuis `bin/gameProfiles`.
Fait tourner la plupart des jeux dans un état jouable.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.cpp"] --> GUI["src/gui"]
  M --> CAFE["src/Cafe"]
  GUI --> IN["src/input"]
  CAFE --> GP["bin/gameProfiles"]
  CAFE --> H264["ih264d"]
```

## Essayer
Aucune commande documentée dans le README : releases ou Flathub ; compilation décrite dans BUILD.md.

## Coût et pièges
Machine 64 bits. La version macOS est expérimentale, avec des performances dégradées sur ARM.

## Ce que ce n'est pas
Aucun jeu n'est fourni.
Ce n'est pas un émulateur parfait : consulter la liste de compatibilité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : loisir, sans apport pour la data ou l'IA.

