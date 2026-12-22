---
schema: 1
depot: mavlink/qgroundcontrol
source_readme_sha: 042846cb9d2c2304
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# mavlink/qgroundcontrol

> **Station de contrôle au sol** pour drones compatibles MAVLink, dont PX4 et ArduPilot.

## Le problème
Piloter et régler un drone autonome exige une interface pour préparer les missions, suivre la télémétrie et calibrer les capteurs.

## Ce que ça fait vraiment
Planifie des missions par points de passage, relevés et inspections.
Affiche le vol en direct avec carte, instruments et vidéo GStreamer.
Guide la calibration et permet d'éditer les paramètres.
Suit plusieurs véhicules et fournit inspecteur MAVLink et analyse des journaux.

## Comment c'est branché
```mermaid
flowchart TD
  OP["Operateur"] --> LM["LinkManager.cc"]
  LM --> MAV["MAVLinkProtocol.h"]
  MAV --> REG["MultiVehicleManager.h"]
  REG --> VEH["Vehicle.h"]
  MIS["MissionController.cc"] --> VEH
  OP --> MIS
  OP --> VID["VideoManager.cc"]
```

## Essayer
Aucune commande documentée : télécharger la version stable, la compilation étant décrite dans le guide développeur.

## Coût et pièges
Gratuit, sous Windows, macOS, Linux, Android et iOS. Il faut un drone ou un simulateur compatible MAVLink pour en tirer quelque chose.

## Ce que ce n'est pas
Ce n'est pas un autopilote : le vol est géré par PX4 ou ArduPilot sur le véhicule. Ce n'est pas un outil d'analyse de données généraliste.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf projet drone, où les journaux de vol pourraient alimenter une analyse, car l'outil vise le pilotage et non la data.

