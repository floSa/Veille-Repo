---
schema: 1
depot: raspberrypi/pico-sdk
source_readme_sha: bc438bc2b70ce073
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# raspberrypi/pico-sdk

> **Kit officiel** C et C++ pour programmer les microcontrôleurs Raspberry Pi RP2040 et RP2350.

## Le problème
Programmer un microcontrôleur à partir des registres et de la fiche technique est lent.

## Ce que ça fait vraiment
Fournit en-têtes, bibliothèques et système de build CMake ou Bazel.
Couvre PIO, temporisateurs, USB, multicoeur, Wi-Fi et Bluetooth.
Un seul programme tourne, avec un `main()` classique.
Compile aussi en RISC-V pour le RP2350.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["pico_sdk_import.cmake"] --> CM["pico_sdk_init.cmake"]
  CM --> TC["cmake/"]
  TC --> RP["src/rp2_common"]
  RP --> COM["src/common"]
  BRD["src/boards"] --> RP
  PIO["tools/pioasm"] --> RP
```

## Essayer
```bash
sudo apt install cmake python3 build-essential gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib
cmake -S . -B build
cmake --build build --target hello_world
```

## Coût et pièges
Il faut une carte Pico, CMake 3.13 ou plus et un compilateur croisé. Préciser `PICO_BOARD` pour les autres cartes.

## Ce que ce n'est pas
Ce n'est pas un système d'exploitation. Ce n'est pas MicroPython, qui est construit par-dessus.

## Alternatives
- raspberrypi/pico-extras : bibliothèques pas encore intégrées au kit.

## Pour toi
À ignorer sauf projet embarqué avec capteurs : le travail se fait en C, loin des outils data habituels.

