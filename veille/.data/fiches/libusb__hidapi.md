---
schema: 1
depot: libusb/hidapi
source_readme_sha: 29a2581cc350fa4e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# libusb/hidapi

> Bibliothèque C multiplateforme pour dialoguer avec les périphériques HID USB et Bluetooth.

## Le problème
Chaque système expose les périphériques HID par une interface différente.

## Ce que ça fait vraiment
Une API commune pour énumérer, lire et écrire des rapports.
Backends Windows, Linux hidraw, libusb et macOS.
Se lie en bibliothèque partagée ou s'embarque en un fichier source par plateforme.

## Comment c'est branché
```mermaid
flowchart TD
  API["hidapi.h"] --> LX["linux/hid.c"]
  API --> LU["libusb/hid.c"]
  API --> MA["mac/hid.c"]
  API --> WN["windows/hid.c"]
  CM["CMakeLists.txt"] --> API
  HT["hidtest"] --> API
```

## Essayer
```bash
sudo apt install libhidapi-dev
```

## Coût et pièges
Règle udev nécessaire sous Linux sans root. Le backend libusb ignore le Bluetooth. Écrire au hasard peut casser un appareil.

## Ce que ce n'est pas
Ne donne pas accès aux claviers et souris exclus de hidraw.

## Alternatives
- hidapitester : application console pour essayer un appareil sans coder.

## Pour toi
À surveiller pour lire des capteurs USB HID dans une collecte de données ; sinon sans objet.

