---
schema: 1
depot: GregTech-Odyssey/GregTech-Odyssey
source_readme_sha: fe9be7a30b68582c
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# GregTech-Odyssey/GregTech-Odyssey

> **Modpack Minecraft** technique et magique bâti sur GregTech Modern, pour joueurs de progression longue.

## Le problème
Assembler des mods techniques et magiques en une progression cohérente et fluide est long et fragile.

## Ce que ça fait vraiment
Fournit un pack client importable dans CurseForge ou d'autres lanceurs, et un paquet serveur.
Ajoute des machines, des mods de magie et GTOCore (progression, parallélisme de recettes, multithreading), guidés par des quêtes.

## Comment c'est branché
```mermaid
flowchart TD
  P(("Player")) --> C["Client pack"]
  P --> L["Minecraft launcher"]
  G["GregTech Modern"] --> K["GTOCore features"]
  P --> Q["Quest progression"]
  Q --> QC["Quest chapters"]
  GC["gtceu.yaml"] --> G
```

## Essayer
Aucune commande documentée : télécharger le zip depuis les Releases et l'importer dans le lanceur.

## Coût et pièges
Gratuit, mais il faut Minecraft et un pack de ce volume demande de la mémoire (besoin non chiffré). Les releases « Pre-release » sont des versions de développement.

## Ce que ce n'est pas
Pas un code applicatif réutilisable : surtout de la configuration et des ressources.
Le contenu tiers garde ses licences propres, certaines « All Rights Reserved » avec permission.

## Alternatives
- Aucune citée dans le README comme remplaçante.

## Pour toi
Ignorer : c'est un jeu, sans brique technique transposable à un projet IA ou MLOps.

