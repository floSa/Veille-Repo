---
schema: 1
depot: ndeadly/MissionControl
source_readme_sha: 5fcd784b1d26c1c7
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# ndeadly/MissionControl

> **Module qui fait accepter des manettes d'autres consoles** par une Nintendo Switch modifiée.

## Le problème
La Switch n'accepte pas nativement en Bluetooth les manettes PlayStation, Xbox ou Wii.

## Ce que ça fait vraiment
Module système Atmosphère qui présente les manettes comme des Pro Controller, jusqu'à huit, avec vibrations et mouvement si compatibles.
Appairage et remappage par les menus natifs, réglages par fichier `.ini`.

## Comment c'est branché
```mermaid
flowchart TD
  M["mcmitm_main.cpp"] --> BT["bluetooth_mitm/"]
  M --> BTM["btm_mitm/"]
  M --> USB["mc_usb_handler.cpp"]
  BT --> CM["controller_management.cpp"]
  CM --> SW["switch_controller.cpp"]
  DS["dualshock4_controller.cpp"] --> SW
```

## Essayer
Aucune commande : extraire le zip de la release à la racine de la carte SD, puis redémarrer.

## Coût et pièges
Console « hackable » avec Atmosphère obligatoire, version 1.12.3 minimum sur firmware 23.6.0+. Risque de bannissement en ligne.

## Ce que ce n'est pas
Pas de Bluetooth LE ni de manettes USB filaires, et pas de réveil de la console.

## Alternatives
- sys-con (cathery) : manettes USB, utilisable en même temps.

## Pour toi
À ignorer : bidouille de console de jeu, sans intérêt professionnel.

