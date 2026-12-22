---
schema: 1
depot: OpenHD/OpenHD
source_readme_sha: 800c33ea32763b36
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# OpenHD/OpenHD

> **Liaison vidéo et télémétrie** longue portée par adaptateurs Wi-Fi ordinaires, pour drones.

## Le problème
Le Wi-Fi standard ne convient pas à la vidéo à faible latence sur longue distance.

## Ce que ça fait vraiment
Configure l'adaptateur Wi-Fi en diffusion, proche d'un émetteur vidéo analogique.
Transporte vidéo haute définition, télémétrie bidirectionnelle, audio et radiocommande sur un canal.
Des images prêtes à l'emploi et une application au sol (QOpenHD) complètent le noyau.

## Comment c'est branché
```mermaid
flowchart TD
  CM["ohd_common"] --> VI["ohd_video"]
  CM --> TE["ohd_telemetry"]
  VI --> IF["ohd_interface WiFi"]
  TE --> IF
  BR["Buildroot/openhd"] --> VI
  SY["systemd services"] --> IF
```

## Essayer
Aucune commande documentée. Utiliser les images du dépôt OpenHD-ImageBuilder et le wiki.

## Coût et pièges
Matériel à acheter : ordinateurs embarqués et adaptateurs Wi-Fi compatibles. La réglementation radio s'applique.

## Ce que ce n'est pas
Ce n'est pas un réseau Wi-Fi classique ni un contrôleur de vol.
Logiciel sans garantie, licence GPL-3.0.

## Alternatives
Aucune nommée dans le README ; wifibroadcast est cité comme origine.

## Pour toi
À ignorer, sauf projet de vision embarquée sur drone, car c'est de la radio et du matériel.

