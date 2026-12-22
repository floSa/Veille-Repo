---
schema: 1
depot: raspberrypi/pico-examples
source_readme_sha: 99839f0f6e485958
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# raspberrypi/pico-examples

> Recueil officiel d'exemples C pour les cartes Raspberry Pi Pico et leur SDK.

## Le problème
Programmer un microcontrôleur depuis la documentation seule est long. Il manque un point de départ qui compile pour chaque périphérique.

## Ce que ça fait vraiment
Chaque dossier illustre une fonction : GPIO, I2C, SPI, DMA, PIO, deux cœurs, Wi-Fi, Bluetooth. Un CMake racine inclut tous les sous-dossiers et produit un binaire UF2 par exemple. La plupart visent RP2040 et RP2350, certains un seul des deux. Des UF2 précompilés existent pour les premiers essais.

## Comment c'est branché
```mermaid
flowchart TD
  SDK["pico_sdk_import.cmake"] --> CM["CMakeLists.txt"]
  CM --> I2C["i2c"]
  CM --> PIO["pio"]
  CM --> MC["multicore"]
  CM --> WF["pico_w/wifi"]
  CM --> BT["bluetooth/btstack_examples"]
```

## Essayer
Aucune commande complète dans le README, qui renvoie au guide de démarrage et au README de pico-sdk. Il cite les options CMake `-DPICO_PLATFORM=rp2350` et `-DPICO_BOARD=pico2`.

## Coût et pièges
Il faut le SDK, une chaîne de compilation C et une carte. Wi-Fi, Bluetooth et FreeRTOS demandent la bonne carte ou des chemins supplémentaires.

## Ce que ce n'est pas
Ce ne sont pas des applications finies ni du MicroPython. Certains exemples accèdent au matériel de façon déconseillée, à but pédagogique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf projet embarqué avec une Pico : c'est une référence matérielle, pas un outil data ou MLOps.

