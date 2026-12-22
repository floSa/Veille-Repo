---
schema: 1
depot: iNavFlight/inav
source_readme_sha: 8efab8ef862f67b5
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# iNavFlight/inav

> **Firmware de contrôleur de vol avec navigation** pour drones, ailes volantes, rovers et bateaux.

## Le problème
Un drone autonome a besoin de maintien de position, de retour au point de départ et de missions.

## Ce que ça fait vraiment
Tourne sur les contrôleurs F4, AT32, F7 et H7.
Offre maintien de position et d'altitude, retour au départ et missions par points de passage.
Gère OSD, journal Blackbox et télémétrie (MAVLink, CRSF).
Se configure avec INAV Configurator.

## Comment c'est branché
```mermaid
flowchart TD
  CMK["CMakeLists.txt"] --> MAIN["src/main"]
  SH["build.sh"] --> CMK
  LIB["lib/main"] --> MAIN
  BL["src/bl"] --> MAIN
  BRD["board/"] --> BL
  TST["src/test"] --> MAIN
```

## Essayer
Aucune commande documentée : télécharger le firmware et le flasher avec le configurateur.

## Coût et pièges
Matériel drone nécessaire. Les cartes STM32 F411 ne sont plus prises en charge et les GPS antérieurs à UBLOX M8 non plus depuis INAV 9.

## Ce que ce n'est pas
Pas un logiciel pour PC ni un simulateur grand public.
Les anciens réglages de filtrage peuvent demander un recalibrage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : systèmes embarqués pour drones, sans rapport direct avec la data ou l'IA.

