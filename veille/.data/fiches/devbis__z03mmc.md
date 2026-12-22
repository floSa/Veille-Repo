---
schema: 1
depot: devbis/z03mmc
source_readme_sha: 282c548d3cd10a6f
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# devbis/z03mmc

> **Firmware Zigbee** pour le capteur Xiaomi LYWSD03MMC, destiné à la domotique locale.

## Le problème
Ce capteur de température parle Bluetooth, alors que beaucoup d'installations domotiques sont en Zigbee.

## Ce que ça fait vraiment
Remplace le firmware : mesures de température, humidité et batterie en clusters ZCL, affichage, calibration, mises à jour par OTA. Compatible Zigbee2MQTT, ZHA et HOMEd.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> M["common/main.c"]
  M --> D["device.c"]
  D --> S["shtv3_sensor.c"]
  S --> Z["zcl_sensorCb.c"]
  Z --> A["zb_appCb.c"]
  D --> L["lcd.c"]
```

## Essayer
```sh
docker buildx build --target export --output type=local,dest=build .
python3 TLSR825xComFlasher.py -p /dev/ttyUSB0 wf 0 z03mmc.bin
```

## Coût et pièges
Il faut le capteur, un coordinateur Zigbee et, pour le flash filaire, un adaptateur USB-série avec une résistance. Un flash raté peut demander un effacement complet.

## Ce que ce n'est pas
Ne fonctionne pas avec MiHome ni deCONZ. Ne convient pas à d'autres capteurs que ce modèle.

## Alternatives
- pvvx/ATC_MiThermometer : firmware personnalisé restant en Bluetooth.
- atc1441/ATC_MiThermometer : première version Bluetooth.

## Pour toi
Ignorer sauf projet de collecte de mesures domestiques : c'est du firmware embarqué, loin du métier.

