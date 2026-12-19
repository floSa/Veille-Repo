---
schema: 1
depot: X-F1REBALL-X/HearBridge-PS5
source_readme_sha: 4613e76d07b6ab97
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# X-F1REBALL-X/HearBridge-PS5

> Charge utile pour PS5 débridée qui envoie le son jeu et système vers un casque Bluetooth.

## Le problème
La PS5 ne gère pas bien les casques Bluetooth ordinaires pour l'audio jeu et système.

## Ce que ça fait vraiment
Un fichier ELF s'envoie au chargeur de la console (port 9021) et se pilote depuis une page web servie par la console (port 6767). Il utilise la puce Bluetooth interne ou une clé USB (Realtek RTL8761BU, CSR8510). Une carte ESP32-S3 ou S2 optionnelle permet de garder l'audio 3D Tempest.

## Comment c'est branché
```mermaid
flowchart LR
    A["Audio PS5"] --> B["Charge utile HearBridge : ELF"]
    B --> C["Bluetooth interne"]
    B --> D["Clé USB Bluetooth"]
    C --> E["Casque"]
    D --> E
    F["ESP32 : sortie USB 3D"] --> B
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```sh
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
make ps5
make test
```

## Coût et pièges
Gratuit, mais il faut une PS5 débridée. La puce interne partagée avec la manette peut provoquer des coupures : une clé USB est conseillée pour jouer. Seul le RTL8761BU est testé sur matériel.

## Ce que ce n'est pas
Pas un outil pour console non modifiée. Il ne concerne pas le travail data ou IA.

## Alternatives
Aucune alternative nommée dans le README (une famille PS4 et navigateur est mentionnée).

## Pour toi
À ignorer : outil de loisir pour console débridée, hors du champ data, IA ou MLOps.

