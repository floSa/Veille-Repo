---
schema: 1
depot: geo-tp/ESP32-Bit-Pirate
source_readme_sha: f8f1d75eeb650801
ecrite_le: 2026-12-23
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# geo-tp/ESP32-Bit-Pirate

> **Firmware** qui transforme une carte ESP32 en analyseur de bus, pour bricoleurs électroniques.

## Le problème
Explorer un composant inconnu demande souvent un outil différent pour chaque protocole.
Écrire un programme jetable pour chaque essai fait perdre du temps.

## Ce que ça fait vraiment
Un terminal série ou web accepte des commandes par mode : I2C, SPI, UART, CAN, JTAG, infrarouge, Bluetooth, Wi-Fi, Sub-GHz, RFID.
Il lit et vide des EEPROM et des mémoires flash, et écoute plusieurs protocoles.
Des scripts Python le pilotent par le port série.
Le Cardputer peut fonctionner seul, avec son clavier et son écran.

## Comment c'est branché
```mermaid
flowchart TD
  S["SerialTerminalInput.cpp"] --> C["CommandLineManager.cpp"]
  W["WebTerminalInput.cpp"] --> C
  C --> V["src/Views"]
  K["src/Controllers"] --> D["ActionDispatcher.cpp"]
  K --> G["States/GlobalState.h"]
  K --> SV["src/Services"]
  K --> V
```

## Essayer
```bash
mode
help
scan
sniff
```
Ces commandes se tapent dans le terminal du firmware, après flashage par le Web Flasher.

## Coût et pièges
Firmware gratuit, mais il faut acheter une carte ESP32. Tensions de 3,3 V ou 5 V uniquement, sous peine d'abîmer la carte.
Certaines fonctions radio (déauthentification, rejeu, clonage) sont réglementées : autorisation requise.

## Ce que ce n'est pas
Pas un instrument de mesure calibré ni le Bus Pirate d'origine, dont il s'inspire.
Pas un permis d'agir sur des appareils tiers. Le dépôt paraît partager son contenu avec geo-tp/ESP32-Bus-Pirate.

## Alternatives
Aucun dépôt tiers nommé dans le README.

## Pour toi
À ignorer pour un profil data ou MLOps : outil d'électronique embarquée, utile seulement si tu débogues du matériel.

