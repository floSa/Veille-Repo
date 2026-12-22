---
schema: 1
depot: StuckAtPrototype/AirCube
source_readme_sha: ee5bf28ccca34d67
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: payant
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# StuckAtPrototype/AirCube

> **Capteur de qualité d'air ouvert pour Home Assistant, via Zigbee, Bluetooth ou USB.**

## Le problème
Savoir quand aérer demande des mesures, et les capteurs grand public dépendent souvent d'un cloud.

## Ce que ça fait vraiment
Mesure température, humidité, eCO2, eTVOC et un indice COV ; la version Pro ajoute le CO2 réel et la lumière. Une LED indique l'état. Firmware, circuit, boîtier, application web et Windows sont ouverts.

## Comment c'est branché
```mermaid
flowchart TD
  MC["firmware/main/main.c"] --> DR["ens16x_driver.c / scd41.c"]
  DR --> EV["environmental.c"]
  EV --> LD["led.c"]
  EV --> ZB["zigbee.c"]
  EV --> BL["ble_bthome.c"]
  ZB --> ZH["zha/aircube.py"]
  SP["serial_protocol.c"] --> WS["web/js/serial.js"]
```

## Essayer
```bash
git clone https://github.com/StuckAtPrototype/AirCube.git
cd AirCube/scripts
pip install -r requirements.txt
python aircube_app.py
```

## Coût et pièges
Matériel à acheter ou assembler ; clé Zigbee d'environ 13 $ pour Zigbee. Chauffe de 3 minutes, environ 1 heure au premier démarrage.

## Ce que ce n'est pas
L'eCO2 de la version de base est une estimation à partir des COV, pas une mesure de CO2. AQI-S est obsolète et vaut 0.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu veux une source de séries temporelles maison (CSV, Home Assistant) pour un projet data personnel.

