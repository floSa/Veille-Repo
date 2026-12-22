---
schema: 1
depot: vcmi/vcmi
source_readme_sha: 0f4fa94645d62dcc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# vcmi/vcmi

> **Moteur libre** recréant Heroes of Might and Magic III, pour joueurs et moddeurs.

## Le problème
Le jeu d'origine est fermé, peu moddable et difficile à faire tourner sur les systèmes récents ou mobiles.
Ce moteur le recrée avec des possibilités étendues.

## Ce que ça fait vraiment
Réimplémente les règles dans une bibliothèque paramétrée par des fichiers JSON.
Tourne sur Windows, macOS, Linux, Android et iOS, avec lanceur de mods et éditeur de cartes.
Plusieurs IA de jeu et scripts Lua.
Environ trois versions majeures par an.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["client"] --> LIB["lib"]
  LIB --> CFG["config JSON"]
  MODS["Mods"] --> CFG
  AI["AI/Nullkiller2"] --> LIB
  EDT["mapeditor"] --> LIB
  LCH["launcher"] --> MODS
```

## Essayer
Aucune commande documentée dans le README : télécharger la release et suivre le guide d'installation de sa plateforme.

## Coût et pièges
Gratuit, GPL-2.0. Les sauvegardes d'une autre version majeure ne sont généralement pas compatibles.

## Ce que ce n'est pas
Ce n'est pas le jeu complet : le moteur recrée l'original, dont les données ne sont pas décrites ici comme fournies.
Les builds quotidiens ne sont pas garantis stables.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer, sauf curiosité pour les IA de jeu (dossier AI) : c'est un loisir, pas un outil data.

