---
schema: 1
depot: iDroid-Project/openiBoot
source_readme_sha: b8d9b77dc72861f3
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# iDroid-Project/openiBoot

> **Chargeur de démarrage libre pour lancer Linux ou Android sur anciens appareils Apple.**

## Le problème
Le chargeur d'origine d'Apple ne démarre que iOS.

## Ce que ça fait vraiment
Initialise le matériel selon la plateforme, affiche un menu de démarrage configurable par `menu.lst`.
Lit les noyaux sur la NAND via des couches FTL et HFS.
Couvre l'iPhone 2G à 4, l'iPad 1G et l'Apple TV 2G.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["openiboot.c"] --> CMD["commands.c"]
  INIT --> MENU["menu/menu.c"]
  INIT --> PLAT["plat-a4/"]
  PLAT --> NAND["nand.c et ftl.c"]
  MENU --> HFS["hfs/"]
  CMD --> USB["usb.c"]
```

## Essayer
```bash
scons iPhone3GS
scons iPhone4
```

## Coût et pièges
L'écriture NAND sur puce A4 peut abîmer durablement l'appareil, selon le README.
Projet arrêté depuis 2022, matériel très ancien.

## Ce que ce n'est pas
Pas utilisable sur un iPhone récent.
Pas un système Android prêt à l'emploi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : archéologie matérielle risquée, sans lien avec la data.

