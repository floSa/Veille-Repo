---
schema: 1
depot: qmk/qmk_firmware
source_readme_sha: 1d31f01380c09a2d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# qmk/qmk_firmware

> **Firmware de claviers** personnalisables pour microcontrôleurs AVR et ARM, destiné aux amateurs.

## Le problème
Un clavier d'usine impose sa disposition et ses fonctions. Les réécrire suppose de gérer le protocole USB et le matériel de chaque carte.

## Ce que ça fait vraiment
Fournit la logique clavier dans `quantum/`, le protocole USB dans `tmk_core`, des drivers et des couches `platforms/`. Des milliers de cartes sont décrites dans `keyboards/`. Le Makefile ou la CLI Python choisit une carte et produit le binaire.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile et builddefs/"] --> KB["keyboards/"]
  PY["lib/python CLI qmk"] --> DA["data/"]
  DA --> KB
  KB --> QT["quantum/"]
  QT --> TMK["tmk_core/protocol"]
  QT --> DR["drivers/"]
  TMK --> PF["platforms/"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à docs.qmk.fm.

## Coût et pièges
Gratuit. Il faut un clavier compatible et une chaîne de compilation AVR ou ARM ; les étapes sont dans la documentation externe.

## Ce que ce n'est pas
Ce n'est pas un logiciel de remappage côté système d'exploitation : on reprogramme le clavier lui-même. La licence GPL-2.0 s'applique aux dérivés distribués.

## Alternatives
- tmk_keyboard : le firmware dont QMK est issu.

## Pour toi
À ignorer pour le travail, car c'est du firmware embarqué pour claviers, utile seulement par goût personnel.

