---
schema: 1
depot: CTCaer/hekate
source_readme_sha: a4da6b96392532a7
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# CTCaer/hekate

> **Bootloader graphique pour Nintendo Switch, avec outils de sauvegarde et de partitionnement.**

## Le problème
Démarrer plusieurs systèmes sur une Switch modifiée et sauvegarder sa mémoire demande des outils épars.
Une erreur peut coûter la console.

## Ce que ça fait vraiment
Lance le système d'origine ou modifié, Android, Linux ou d'autres charges utiles.
Sauvegarde et restaure l'eMMC, crée des emuMMC, partitionne la carte SD.
Expose la console en stockage USB ou manette, avec interface tactile Nyx.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["bootloader/main.c"] --> CFG["config.c"]
  MAIN --> HOS["hos/hos.c"]
  MAIN --> L4T["l4t/l4t.c"]
  MAIN --> NYX["nyx_gui/nyx.c"]
  NYX --> PART["gui_tools_partition_manager.c"]
  PART --> SD["bdk/storage/sdmmc.c"]
```

## Essayer
Aucune commande documentée dans le README ; la configuration se fait dans `bootloader/hekate_ipl.ini` ou depuis Nyx.

## Coût et pièges
Suppose une Switch capable de charger un bootloader tiers, avec risque de brique ou de bannissement.
Modifier la console peut enfreindre les conditions de Nintendo.

## Ce que ce n'est pas
Pas l'exploit qui ouvre la console, ni un firmware alternatif complet.
Le README ne traite pas des aspects légaux.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : bricolage de console, sans rapport avec la data, l'IA ou le MLOps.

