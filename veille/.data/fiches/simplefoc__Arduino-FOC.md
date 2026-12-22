---
schema: 1
depot: simplefoc/Arduino-FOC
source_readme_sha: f0560d47db4d3598
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# simplefoc/Arduino-FOC

> **Bibliothèque Arduino** de commande vectorielle pour moteurs BLDC et pas à pas, multi-microcontrôleurs.

## Le problème
La commande FOC est complexe à écrire et les solutions existantes sont liées à un matériel précis.
Changer de microcontrôleur ou de capteur oblige souvent à tout réécrire.

## Ce que ça fait vraiment
Les classes moteur lisent un capteur, calculent les phases et pilotent un driver PWM.
Le code bas niveau est spécifique à chaque famille : STM32, ESP32, Teensy, RP2040, SAMD et autres.
Boucles de couple, vitesse et position, avec mesure de courant optionnelle.
`Commander` permet le réglage par port série.

## Comment c'est branché
```mermaid
flowchart TD
  base["FOCMotor.cpp"] --> bldc["BLDCMotor.cpp"]
  base --> step["StepperMotor.cpp"]
  sens["src/sensors/"] --> bldc
  bldc --> drv["src/drivers/"]
  drv --> hws["hardware_specific/"]
  bldc --> cs["src/current_sense/"]
  cmd["Commander.cpp"] --> bldc
```

## Essayer
```bash
cd #Arduino libraries folder
git clone https://github.com/simplefoc/Arduino-FOC.git
```

## Coût et pièges
Bibliothèque MIT gratuite, mais moteur, driver, capteur et carte sont à acheter.
Les contributions vont sur la branche `dev`.

## Ce que ce n'est pas
Pas un produit prêt à brancher : le réglage des boucles et le câblage restent à ta charge.
Pas limité aux cartes officielles SimpleFOC.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour un profil data / IA / MLOps : c'est de l'embarqué et de la robotique, utile seulement pour un projet matériel.

