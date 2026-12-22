---
schema: 1
depot: espressif/arduino-esp32
source_readme_sha: f7b3d2c6c85e4ff8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# espressif/arduino-esp32

> **Cœur Arduino pour les puces ESP32**, pour programmer des objets connectés.

## Le problème
Sans lui, programmer un ESP32 impose de passer directement par le SDK bas niveau d'Espressif.

## Ce que ça fait vraiment
Démarre le système puis enchaîne `setup` et `loop` d'un sketch Arduino.
Fournit des bibliothèques pour bus, USB, Wi-Fi, Ethernet, BLE, Zigbee, Thread et Matter.
Ajoute serveur web, client HTTP avec TLS, mises à jour de firmware et systèmes de fichiers.
Utilisable comme composant ESP-IDF.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["cores/esp32/main.cpp"] --> SK["sketch setup/loop"]
  SK --> API["Arduino.h"]
  API --> HAL["esp32-hal.h"]
  SK --> WIFI["WiFi.cpp"]
  SK --> HTTP["HTTPClient.cpp"]
  HTTP --> TLS["ssl_client.cpp"]
  SK --> OTA["Updater.cpp"]
```

## Essayer
Aucune commande documentée dans le README ; voir la documentation en ligne.

## Coût et pièges
Gratuit, LGPL-2.1, mais il faut une carte ESP32. Passer de la version 2.x à 3.x demande le guide de migration.

## Ce que ce n'est pas
Pas un environnement pour un Arduino classique.
Pas le SDK ESP-IDF lui-même.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf projet de capteurs, car l'embarqué est hors de la data et du MLOps ; pertinent si tu dois collecter des données terrain.

