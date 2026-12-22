---
schema: 1
depot: jomjol/AI-on-the-edge-device
source_readme_sha: 9402ad436a05604d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# jomjol/AI-on-the-edge-device

> **Firmware ESP32-CAM qui lit compteurs d'eau, gaz ou électricité avec un modèle embarqué.**

## Le problème
Les anciens compteurs ne communiquent pas.
Relever à la main ne donne aucune série temporelle.

## Ce que ça fait vraiment
Photographie le compteur à intervalles, aligne l'image, découpe les zones et lit les chiffres avec TensorFlow Lite sur la carte.
Publie via MQTT, InfluxDB ou REST, avec intégration Home Assistant.
Interface web et mises à jour OTA.

## Comment c'est branché
```mermaid
flowchart TD
  FC["ClassFlowControll.cpp"] --> TAKE["ClassFlowTakeImage.cpp"]
  FC --> ALI["ClassFlowAlignment.cpp"]
  FC --> CNN["ClassFlowCNNGeneral.cpp"]
  CNN --> TFL["CTfLiteClass.cpp"]
  FC --> POST["ClassFlowPostProcessing.cpp"]
  POST --> MQ["interface_mqtt.cpp"]
  POST --> IF["interface_influxdb.cpp"]
```

## Essayer
Aucune commande documentée dans le README : flasher par l'installateur web, Flash Tool ou ESPtool, puis préparer la carte SD.

## Coût et pièges
Carte ESP32-CAM à moins de 10 euros, carte SD en FAT et boîtier à imprimer.
Le premier flash se fait en USB.

## Ce que ce n'est pas
Pas une solution de vision générale : elle est conçue pour les compteurs.
La précision n'est pas chiffrée dans le README.

## Alternatives
Aucune citée dans le README.

## Pour toi
À adopter si tu veux un cas concret d'IA embarquée branchée sur InfluxDB ou MQTT, à coût matériel très faible.

