---
schema: 1
depot: awalol/DS5Dongle
source_readme_sha: 11e85b96a0353a22
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# awalol/DS5Dongle

> **Micrologiciel Pico 2 W** qui rend une manette DualSense sans fil vue comme filaire.

## Le problème
En Bluetooth direct, la DualSense perd des fonctions réservées à la liaison filaire, comme les vibrations HD.

## Ce que ça fait vraiment
Relie la manette en Bluetooth et la présente en USB à l'ordinateur.
Vibrations HD, sortie casque et haut-parleur, micro exposé en entrée audio.
Raccourcis personnalisables, réveil du PC en option, réglages par page web.

## Comment c'est branché
```mermaid
flowchart TD
  bt["src/bt.cpp"] --> main["src/main.cpp"]
  main --> fake["src/fake_ds5.h"]
  fake --> usb["src/usb.cpp"]
  main --> audio["src/audio.cpp"]
  main --> btn["src/button_remap.cpp"]
  cfg["src/config.cpp"] --> main
```

## Essayer
```bash
git submodule update --init --recursive
cmake --build build --target ds5-bridge
python tools/config_tool.py shortcut
```

## Coût et pièges
Acheter une Pico 2 W ; glisser le fichier `.uf2` après avoir tenu BOOTSEL.
De légères saccades audio sont signalées ; le réveil ne marche qu'en veille S3.

## Ce que ce n'est pas
Pas un produit Sony.
La Pico W première version n'offre que les vibrations, sans haut-parleur.

## Alternatives
- SundayMoments/DS5_Bridge : davantage de réglages audio, lumière et boutons.
- MarcelineVPQ/DS5Dongle-OLED-Edition : avec écran OLED.
- snipem/DS4Dongle : pour une DualShock 4.

## Pour toi
Ignorer pour le métier : un gadget matériel de jeu.

