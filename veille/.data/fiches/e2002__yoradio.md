---
schema: 1
depot: e2002/yoradio
source_readme_sha: 63c5801f93627397
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# e2002/yoradio

> **Un firmware de webradio pour cartes ESP32 avec écran et commandes.**

## Le problème
Fabriquer une radio internet sur ESP32 demande d'assembler audio, écran, commandes et interface web.

## Ce que ça fait vraiment
Lit des flux via DAC I2S ou module VS1053, ou une carte SD.
Gère de nombreux écrans, boutons, encodeur, télécommande.
Interface web, MQTT, Telnet et composant Home Assistant.
Système de plugins encore en cours.

## Comment c'est branché
```mermaid
flowchart TD
  INO["yoRadio.ino"] --> S["src/main.cpp"]
  O["myoptions.h"] --> S
  MQ["mqttoptions.h"] --> S
  P["examples/plugins"] --> S
  S --> D["data interface web"]
  HA["HA/custom_components"] --> MQ
```

## Essayer
Aucune commande shell documentée : compilation et envoi se font dans l'IDE Arduino.

## Coût et pièges
Matériel à acheter. Arduino IDE 2.x non pris en charge (1.8.19) et cœur ESP32 2.0.0+.
Le point d'accès initial a un mot de passe public à changer de fait en configurant le Wi-Fi.

## Ce que ce n'est pas
Ce n'est pas un appareil prêt à l'emploi ni un service de diffusion.

## Alternatives
Aucune nommée comme concurrent ; KaRadio est cité pour l'import de ses listes.

## Pour toi
À ignorer côté travail : bon bricolage électronique, sans lien avec la data.

