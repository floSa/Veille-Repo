---
schema: 1
depot: esx-framework/esx_core
source_readme_sha: 454ea2f85087812a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# esx-framework/esx_core

> **Framework de jeu de rôle** en Lua pour les administrateurs de serveurs FiveM.

## Le problème
Un serveur de jeu de rôle FiveM a besoin d'une base commune pour les personnages, l'inventaire et les accès. La réécrire pour chaque serveur coûte cher.

## Ce que ça fait vraiment
Le noyau `es_extended` est chargé par `server.cfg` et complété par les ressources d'inventaire, de personnages multiples et de liste blanche. Des scripts SQL initialisent la base de données. Le README se limite au titre.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["server.cfg"] --> ext["es_extended"]
  ext --> lib["esx_lib"]
  inv["esx_inventory"] --> ext
  multi["esx_multicharacter"] --> ext
  wl["esx_whitelist"] --> ext
  sql["[SQL]/legacy.sql"] --> ext
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut un serveur FiveM et une base SQL. Aucune licence déclarée : la réutilisation n'est pas autorisée explicitement.

## Ce que ce n'est pas
Ce n'est pas un jeu autonome ni un serveur clé en main documenté : ce sont des ressources pour FiveM.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est du jeu vidéo en Lua, sans licence ni documentation, et sans lien avec la data.

