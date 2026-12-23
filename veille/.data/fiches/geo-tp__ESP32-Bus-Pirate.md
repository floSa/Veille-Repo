---
schema: 1
depot: geo-tp/ESP32-Bus-Pirate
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

# geo-tp/ESP32-Bus-Pirate

> **Firmware ESP32** d'analyse de bus et de protocoles, à la façon du Bus Pirate.

## Le problème
Tester un capteur ou une mémoire impose sinon un montage et un programme propres à chaque protocole.
Les outils dédiés se multiplient sur l'établi.

## Ce que ça fait vraiment
Une commande saisie dans un shell (série ou web) passe par un contrôleur, puis par une interface de service qui appelle un pilote de lib/.
Couvre I2C, SPI, UART, 1-Wire, CAN, JTAG, infrarouge et plusieurs radios.
Les tests remplacent les services par des faux, sans matériel.
Scripts Python par le port série.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.cpp"] --> SH["src/Shells"]
  SH --> CT["src/Controllers"]
  CT --> IF["src/Interfaces"]
  IF --> SV["src/Services"]
  SV --> RF["lib/RF24"]
  SV --> PN["lib/PN532"]
  T["test"] --> CT
  W["webui/index.h"] --> SH
```

## Essayer
```bash
mode
help
scan
sniff
```
Commandes à saisir dans le terminal du firmware, après installation par le Web Flasher.

## Coût et pièges
Gratuit hors carte ESP32 ; 3,3 V ou 5 V seulement.
Les fonctions radio et réseau offensives (déauthentification, rejeu) exigent une autorisation et le respect de la réglementation.

## Ce que ce n'est pas
Pas le Bus Pirate matériel d'origine, ni un oscilloscope.
Le README est identique à celui de geo-tp/ESP32-Bit-Pirate : ne pas compter les deux comme des projets distincts.

## Alternatives
Aucun dépôt tiers nommé dans le README.

## Pour toi
À ignorer pour un profil data ou MLOps : sujet d'électronique, et doublon apparent du dépôt précédent.

