---
schema: 1
depot: openshwprojects/OpenBK7231T_App
source_readme_sha: 333aa101280b35fd
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# openshwprojects/OpenBK7231T_App

> Firmware alternatif pour modules Tuya et autres puces, compatible MQTT et Home Assistant.

## Le problème
Les objets connectés Tuya dépendent du cloud du fabricant.

## Ce que ça fait vraiment
Remplace le firmware sur de nombreuses puces (Beken, ESP, Bouffalo, Realtek, etc.).
Offre configuration façon Tasmota, OTA, MQTT, scripts, pilotes de capteurs et LED.
Un simulateur Windows permet de tester.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["src/new_cfg.c"] --> DRV["src/driver"]
  DRV --> HAL["src/hal"]
  HAL --> ESP["platforms/ESP-IDF"]
  HAL --> BL["platforms/BL602"]
  BS["build_scripts"] --> CM["obk_main.cmake"]
  SIM["src/sim"] --> HAL
```

## Essayer
Aucune commande documentée : utiliser les binaires de l'onglet Releases ; compilation décrite dans BUILDING.md.

## Coût et pièges
Matériel à flasher (UART, SPI ou JTAG selon la puce). Sauvegarder le firmware d'origine. Aucune licence déclarée.

## Ce que ce n'est pas
Pas universel : des puces sont encore en développement (XR872, BK7252).

## Alternatives
- Tasmota et ESPHome : cités comme équivalents dont OpenBeken est l'alternative.

## Pour toi
À surveiller pour de la domotique locale qui alimente des données capteurs ; sinon hors sujet.

