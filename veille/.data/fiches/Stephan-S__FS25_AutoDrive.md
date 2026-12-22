---
schema: 1
depot: Stephan-S/FS25_AutoDrive
source_readme_sha: c10bbf12862b0d8e
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Stephan-S/FS25_AutoDrive

> **Mod Farming Simulator 25** qui fait conduire les véhicules seuls sur des routes enregistrées.

## Le problème
Les trajets répétitifs entre champs et silos prennent du temps de jeu.
Le joueur doit conduire chaque véhicule.

## Ce que ça fait vraiment
Les véhicules suivent un graphe de routes enregistré, avec recherche de chemin et tâches de conduite.
Les routes se synchronisent entre joueurs et se pilotent par HUD et menus.
Un éditeur de parcours séparé est maintenu ailleurs.

## Comment c'est branché
```mermaid
flowchart TD
  MD["modDesc.xml"] --> REG["register.lua"]
  REG --> AD["scripts/AutoDrive.lua"]
  AD --> SPEC["Specialization.lua"]
  SPEC --> MOD["scripts/Modules"]
  TASK["scripts/Tasks"] --> MOD
  AD --> EVT["scripts/Events"]
```

## Essayer
```bash
curl -LO https://github.com/Stephan-S/FS25_AutoDrive/releases/latest/download/FS25_AutoDrive.zip
```
Le README donne ce lien de téléchargement ; la commande `curl` n'y figure pas.

## Coût et pièges
Il faut Farming Simulator 25.
Dons facultatifs ; 73 tickets ouverts.

## Ce que ce n'est pas
Ce n'est pas un système de conduite autonome réel : il suit des routes du jeu.
Les intersections et placeables préparés sont des mods séparés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : mod de jeu, sans valeur pour la data ou l'IA.

