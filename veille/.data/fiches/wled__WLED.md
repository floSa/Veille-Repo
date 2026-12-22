---
schema: 1
depot: wled/WLED
source_readme_sha: aed2800b77809b5f
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# wled/WLED

> **Firmware ESP32** pilotant des LED adressables par wifi, pour bricoleurs et installateurs lumineux.

## Le problème
Commander des rubans ou matrices LED demande d'écrire soi-même effets, réseau et interface.

## Ce que ça fait vraiment
Offre plus de 200 effets, segments, matrices 2D et HUB75, effets réactifs au son, presets, application mobile, API JSON et HTTP, MQTT, E1.31 et Art-Net. Des usermods étendent le firmware.

## Comment c'est branché
```mermaid
flowchart TD
  UI["data/index.htm"] --> SV["wled_server.cpp"]
  MQ["mqtt.cpp"] --> CR["wled.cpp"]
  SV --> CR
  CR --> FX["FX.cpp"]
  FX --> LED["led.cpp"]
  LED --> BUS["bus_manager.cpp"]
  UM["um_manager.cpp"] --> CR
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à kno.wled.ge.

## Coût et pièges
Firmware gratuit sous EUPL-1.2, matériel à acheter (ESP32, LED). Déconseillé aux personnes sujettes à l'épilepsie photosensible.

## Ce que ce n'est pas
Pas un serveur à installer sur PC : il tourne sur le microcontrôleur. Aucune responsabilité n'est assumée en cas de dommage au matériel.

## Alternatives
Non documenté.

## Pour toi
À ignorer au travail, car c'est de l'éclairage embarqué, à garder pour un loisir.

