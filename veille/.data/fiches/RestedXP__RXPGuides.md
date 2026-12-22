---
schema: 1
depot: RestedXP/RXPGuides
source_readme_sha: 89df8c0757ff49fa
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# RestedXP/RXPGuides

> **Addon affichant des guides de montée de niveau dans World of Warcraft Classic.**

## Le problème
Optimiser la montée de niveau demande de jongler avec des guides externes.
Le README ne détaille rien de plus.

## Ce que ça fait vraiment
Charge des guides par version du jeu et les affiche dans une fenêtre en jeu.
S'appuie sur des bases de quêtes et de vols et sur les librairies Ace.
Permet d'écrire ses propres guides.

## Comment c'est branché
```mermaid
flowchart TD
  TOC["RXPGuides.toc"] --> CORE["RXPGuides.lua"]
  CORE --> LOAD["GuideLoader.lua"]
  LOAD --> GUIDES["Guides"]
  DB["DB"] --> CORE
  CORE --> WIN["GuideWindow.lua"]
  UI["UI/V2"] --> WIN
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut le jeu. La licence n'est pas identifiée ; le modèle tarifaire n'est pas décrit dans le README.

## Ce que ce n'est pas
Ce n'est pas un bot : il affiche des guides.
La documentation de création est sur le site de l'éditeur.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : addon de jeu sans usage professionnel.

