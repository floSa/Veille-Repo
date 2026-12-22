---
schema: 1
depot: mnh-jansson/open-battery-information
source_readme_sha: c01a40598ef1b2ac
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# mnh-jansson/open-battery-information

> **Firmware** Arduino lisant l'état du circuit de gestion de batteries, pour la réparation.

## Le problème
Des batteries sont jetées parce que leur BMS reste verrouillé après un défaut passager.

## Ce que ça fait vraiment
Un Arduino Uno ou ESP32-C3 interroge la batterie sur un bus OneWire modifié et transmet modèle, tensions, températures et cycles à une interface web par port série.

## Comment c'est branché
```mermaid
flowchart TD
  P["platformio.ini"] --> M["src/main.cpp"]
  M --> O["OneWire2.cpp"]
  O --> B["batterie avec BMS"]
  M --> W["interface web Web Serial"]
  V["get_version.py"] --> P
```

## Essayer
Aucune commande documentée : flasher depuis Chrome ou Edge, ou avec PlatformIO dans VS Code.

## Coût et pièges
Carte à acheter et câblage à faire. Manipuler une batterie défectueuse comporte un risque réel.

## Ce que ce n'est pas
Ne garantit pas la réparation. L'application de bureau Python est abandonnée et l'interface web n'est plus dans ce dépôt.

## Alternatives
non documenté

## Pour toi
À surveiller seulement si tu répares du matériel : sinon rien à réutiliser en data.

