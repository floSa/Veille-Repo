---
schema: 1
depot: R-Vaccari/bannerlord-banner-kings
source_readme_sha: eb22eaed0bd8f7b1
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# R-Vaccari/bannerlord-banner-kings

> **Mod et framework** pour Bannerlord ajoutant des systèmes de gestion inspirés de Crusader Kings.

## Le problème
Le jeu de base offre peu de profondeur hors combat : économie, titres, éducation.
Les moddeurs manquent aussi de systèmes réutilisables.

## Ce que ça fait vraiment
Il modifie fortement l'économie et ajoute éducation, titres, population, religions et langues.
Il sert aussi de dépendance à d'autres mods, comme Banner Kings: Cultures Expanded.
Des Behaviours réagissent aux événements du jeu et alimentent des Managers affichés par `UI/`.
Il ne modifie ni la carte, ni les factions, ni les troupes.

## Comment c'est branché
```mermaid
flowchart TD
MOD["_Module/SubModule.xml"] --> CFG["BannerKingsConfig.cs"]
CFG --> MGR["Managers/"]
BEH["Behaviours/"] --> MGR
MGR --> MDL["Models/"]
MGR --> UI["UI/ BannerKingsScreen"]
CHEAT["BannerKingsCheats.cs"] --> MGR
```

## Essayer
Aucune commande documentée : l'installation est décrite dans une page liée par le README.

## Coût et pièges
Il faut le jeu Mount & Blade: Bannerlord ; le mod est optimisé pour une nouvelle partie.
Le support passe par Discord, sans garantie. Dernier push de janvier 2025.

## Ce que ce n'est pas
Pas un mod de carte, de factions ou de troupes.
Le wiki est déclaré inachevé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un mod de jeu en C# sans lien avec la data, l'IA ou le MLOps.

