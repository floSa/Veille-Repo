---
schema: 1
depot: merbanan/rtl_433
source_readme_sha: c3fd233108b5d524
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# merbanan/rtl_433

> **Récepteur radio logiciel qui décode les capteurs sans fil des bandes ISM en données structurées.**

## Le problème
Stations météo, TPMS ou compteurs émettent en radio des protocoles propriétaires illisibles sans décodeur.

## Ce que ça fait vraiment
Lit des échantillons d'un récepteur SDR ou d'un fichier.
Détecte et découpe les impulsions, puis applique un catalogue de décodeurs de protocoles.
Sort des événements en JSON, CSV, MQTT, InfluxDB, syslog ou HTTP.

## Comment c'est branché
```mermaid
flowchart TD
  sdr["sdr.c"] --> main["rtl_433.c"]
  main --> base["baseband.c"]
  base --> detect["pulse_detect.c"]
  detect --> slicer["pulse_slicer.c"]
  slicer --> reg["r_api.c"]
  reg --> data["data.c"]
  data --> mqtt["output_mqtt.c"]
```

## Essayer
```bash
sudo apt install rtl-433
brew install rtl_433
rtl_433 -h
```

## Coût et pièges
Logiciel gratuit sous GPL-2.0, mais il faut un récepteur compatible RTL-SDR ou SoapySDR.
Certains protocoles exigent de régler fréquence et taux d'échantillonnage.

## Ce que ce n'est pas
Pas limité au 433 MHz malgré son nom, et pas un émetteur : c'est un récepteur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Une bonne source de données réelles pour un projet IoT ou de séries temporelles, via MQTT ou InfluxDB, si tu as un dongle.

