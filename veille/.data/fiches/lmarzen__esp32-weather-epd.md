---
schema: 1
depot: lmarzen/esp32-weather-epd
source_readme_sha: 7f079df33be961f8
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [clé d'API, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# lmarzen/esp32-weather-epd

> **Station météo** à écran e-paper pour ESP32, à faible consommation, à monter soi-même.

## Le problème
Un afficheur météo permanent consomme trop sur batterie ou dépend d'un appareil du commerce fermé.

## Ce que ça fait vraiment
Interroge OpenWeatherMap (One Call et pollution de l'air), lit température et humidité avec un BME280 et affiche sur un écran de 7,5 pouces. Environ 14 µA en veille et 6 à 12 mois sur 5000 mAh. Langues, unités et formats configurables.

## Comment c'est branché
```mermaid
flowchart TD
  API["API OpenWeatherMap"] --> SRC["platformio/src"]
  CRT["cert/cert.py"] --> SRC
  FNT["fontconvert"] --> INC["platformio/include"]
  ICO["icons generate script"] --> INC
  INC --> SRC
  LIB["platformio/lib"] --> SRC
```

## Essayer
Aucune commande shell : ouvrir le dossier `platformio` dans VSCode, régler `config.cpp` puis téléverser avec PlatformIO.

## Coût et pièges
Matériel à acheter (ESP32, écran, adaptateur, capteur, batterie). La clé One Call 3.0 offre 1 000 appels par jour ; plafonner ce quota pour éviter la facture. Polarité JST non normalisée.

## Ce que ce n'est pas
Ce n'est pas un produit fini : câblage, interrupteurs de l'adaptateur et compilation à faire. Sans Wi-Fi ni API, rien ne s'affiche.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Bricolage électronique agréable, sans valeur pour un travail data ou IA.

