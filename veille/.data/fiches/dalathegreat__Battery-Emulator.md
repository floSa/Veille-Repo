---
schema: 1
depot: dalathegreat/Battery-Emulator
source_readme_sha: 4ede047c59ae39f2
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# dalathegreat/Battery-Emulator

> **Micrologiciel ESP32** qui réutilise des batteries de véhicules électriques en stockage solaire domestique.

## Le problème
Les batteries domestiques coûtent cher au kilowattheure.
Des packs de véhicules accidentés ou en fin de vie restent sans usage.

## Ce que ça fait vraiment
Traduit les messages CAN du pack en un protocole compris par l'onduleur solaire.
Pilote contacteurs et précharge, avec surveillance de sécurité.
Modules distincts par batterie, chargeur et onduleur autour d'un modèle de données central.
Interface web, MQTT, journalisation sur carte SD et mise à jour OTA.

## Comment c'est branché
```mermaid
flowchart TD
  BAT["Pack batterie (CAN)"] --> CAN["Comm_CAN"]
  CAN --> DL["DataLayer"]
  DL --> INV["Inverter Adapters"]
  INV --> RS["Comm_RS485"]
  RS --> OND["Onduleur solaire"]
  DL --> SAF["Safety Monitor"]
  WEB["Webserver"] --> DL
```

## Essayer
```bash
# Aucune commande : utiliser le webinstaller, puis se connecter au
# Wi-Fi « Battery-Emulator » et configurer batterie et onduleur.
```

## Coût et pièges
Carte compatible, batterie, onduleur et câblage haute tension à acheter.
Haute tension dangereuse et réglementée ; changer le mot de passe Wi-Fi par défaut.

## Ce que ce n'est pas
Pas un produit certifié ni une installation clé en main.
Ne fonctionne qu'avec les batteries et onduleurs pris en charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour le métier : c'est de l'énergie et de l'embarqué, intéressant seulement si tu as une installation solaire à étendre.

