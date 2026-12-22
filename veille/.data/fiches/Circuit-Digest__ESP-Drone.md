---
schema: 1
depot: Circuit-Digest/ESP-Drone
source_readme_sha: 3c80c626eadc5434
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# Circuit-Digest/ESP-Drone

> **Projet de drone** ESP32 piloté par Wi-Fi depuis un téléphone, pour bricoleurs en électronique.

## Le problème
Construire un petit drone demande de réunir un firmware de stabilisation et une carte électronique cohérente.

## Ce que ça fait vraiment
Fournit le code du firmware, un binaire prêt à flasher, les fichiers KiCad et la nomenclature de fabrication.
Composants courants : ESP32, MPU6050, moteurs sans noyau, hélices en plastique.
Le projet a évolué vers LiteWing, plateforme qui ajoute maintien d'altitude et de position.

## Comment c'est branché
```mermaid
flowchart TD
  CML["esp-drone/CMakeLists.txt"] --> ESP["Firmware/esp-drone"]
  ESP --> BIN["binaire Firmware"]
  PRO["ESP32 drone.kicad_pro"] --> PCB["ESP32 drone.kicad_pcb"]
  PCB --> PROD["production bom.csv"]
  PCB --> IBOM["ibom.html"]
  BIN --> PCB
```

## Essayer
Aucune commande documentée. Le README renvoie à l'article de Circuit Digest et à une vidéo pour le montage.

## Coût et pièges
Code gratuit, mais carte et composants à acheter. Sans licence déclarée, la réutilisation n'est pas autorisée d'office.
Les explications détaillées sont sur le site, pas dans le dépôt.

## Ce que ce n'est pas
Pas un drone autonome ni un produit fini.
La version d'origine se limite à la stabilisation et au pilotage Wi-Fi.

## Alternatives
Aucun dépôt nommé ; le README pointe vers la plateforme LiteWing pour aller plus loin.

## Pour toi
À ignorer côté data / IA : c'est un atelier d'électronique, et l'absence de licence freine toute réutilisation.

