---
schema: 1
depot: IHP-GmbH/IHP-Open-PDK
source_readme_sha: eb9ccec55ceda6c4
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: []
verdict: ignorer
---

# IHP-GmbH/IHP-Open-PDK

> **Kit de conception ouvert** en BiCMOS 130 nm pour concevoir des puces analogiques et RF.

## Le problème
Les kits de conception de fonderie sont en général fermés.
Sans eux, impossible de concevoir un circuit fabricable avec des outils libres.

## Ce que ça fait vraiment
Il livre cellules logiques, entrées-sorties, SRAM, composants primitifs et modèles SPICE du procédé SG13G2.
Il inclut les règles DRC et LVS pour KLayout et Magic, des symboles pour xschem et Qucs-S, et des tutoriels OpenEMS.
L'arborescence sépare références, outils, documentation et tests, pilotés par des Makefile.

## Comment c'est branché
```mermaid
flowchart TD
  PDK["ihp-common/pdk.mk"] --> MK1["Makefile.sg13g2"]
  MK1 --> REF1["libs.ref GDS LEF Liberty"]
  MK1 --> TECH1["libs.tech KLayout Magic ngspice"]
  QA1["libs.qa tests"] --> REF1
  DOC1["libs.doc"] --> TECH1
  VER["versions.txt"] --> TECH1
```

## Essayer
Aucune commande dans le README : il renvoie au guide d'installation et à ReadTheDocs.

## Coût et pièges
Gratuit, mais la fabrication passe par la fonderie IHP.
Les versions d'outils testées figurent dans `versions.txt`. Le contenu est déclaré en aperçu.

## Ce que ce n'est pas
Ce n'est pas un kit prêt pour la production, selon IHP.
Ce n'est pas un outil de CAO : ce sont des données pour des outils tiers.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est de la conception de circuits intégrés, hors du champ data et IA.

