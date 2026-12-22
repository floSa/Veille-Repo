---
schema: 1
depot: Creators-of-Create/Create
source_readme_sha: 8254aafc22417359
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Creators-of-Create/Create

> **Mod Minecraft d'automatisation mécanique**, de construction et de décoration pour les joueurs.

## Le problème
Le jeu de base offre peu de moyens de bâtir des machines mobiles et des chaînes de traitement.

## Ce que ça fait vraiment
Le joueur assemble des structures mobiles à partir de blocs ; le moteur les capture et les déplace en conservant les inventaires.
Ajoute machines cinétiques, traitement de fluides et d'objets, logistique par colis et trains.
Expose des API d'enregistrement et de stockage monté.

## Comment c'est branché
```mermaid
flowchart TD
  C["Create.java"] --> B["AllBlocks.java"]
  C --> ST["AllMountedStorageTypes"]
  CT["Contraption.java"] --> SM["MountedStorageManager"]
  CT --> ME["AbstractContraptionEntity"]
  SM --> IS["MountedItemStorage"]
  SM --> FS["MountedFluidStorage"]
```

## Essayer
Aucune commande documentée ; le mod se télécharge sur Curseforge ou Modrinth.

## Coût et pièges
Gratuit, mais exige Minecraft et Java. Plus de 1 300 issues ouvertes au catalogue.

## Ce que ce n'est pas
Pas le portage Fabric, qui vit à part.
Le README est presque vide : la documentation est ailleurs.

## Alternatives
Aucune nommée par un dépôt dans le README.

## Pour toi
Un mod de jeu, hors de tout usage professionnel data.

