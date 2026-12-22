---
schema: 1
depot: balakethelock/SuperAPI
source_readme_sha: e141be4f6b2d2cff
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# balakethelock/SuperAPI

> **Addon pour client WoW vanilla** reliant un mod compagnon à l'interface d'origine.

## Le problème
Les fonctions ajoutées par le mod ne sont pas accessibles dans l'interface par défaut.

## Ce que ça fait vraiment
Ajoute une icône de minimap pour les réglages (autoloot, champ de vision, sons, cercle de ciblage), le mouseover sur les cadres d'unité, les charges d'objets et des liens de sorts en chat.

## Comment c'est branché
```mermaid
flowchart TD
  TOC["SuperAPI.toc"] --> LUA["SuperAPI.lua"]
  LUA --> ACE["AceAddon-2.0"]
  LUA --> HOOK["AceHook-2.1"]
  LUA --> OPT["SuperAPIOptions.lua"]
  OPT --> DB["AceDB-2.0"]
  OPT --> DD["Dewdrop-2.0"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Suppose le mod compagnon ; avec le quickloot de Vanilla Tweaks, les options d'autoloot sont inversées. Aucune licence.

## Ce que ce n'est pas
Ce n'est pas le mod lui-même.

## Alternatives
- balakethelock/SuperAPI_Castlib : module de barres d'incantation complémentaire.

## Pour toi
À ignorer : addon de jeu, sans rapport avec un travail data ou IA.

