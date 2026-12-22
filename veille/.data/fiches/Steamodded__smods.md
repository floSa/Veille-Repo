---
schema: 1
depot: Steamodded/smods
source_readme_sha: 0bfc94e6273fa2f7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Steamodded/smods

> **Chargeur** de mods et API Lua pour le jeu Balatro, destiné aux moddeurs et joueurs.

## Le problème
Balatro n'offre pas de point d'extension pour ajouter cartes, mécaniques ou textes.

## Ce que ça fait vraiment
Des patchs lovely injectent le chargeur dans le jeu.
La phase preflight charge les mods, puis `src/core.lua` expose objets de jeu, interface et utilitaires.
Un mod est un fichier ou un dossier déposé dans Mods.

## Comment c'est branché
```mermaid
flowchart TD
  LOV["lovely/*.toml"] --> PRE["src/preflight"]
  PRE --> CORE["src/core.lua"]
  CORE --> GO["src/game_object.lua"]
  CORE --> UI["src/ui.lua"]
  CORE --> LIBS["libs"]
  UI --> LOC["localization"]
```

## Essayer
Aucune commande dans le README : suivre les instructions d'installation liées, puis déposer les mods dans Mods.

## Coût et pièges
Gratuit, mais il faut posséder Balatro. La documentation est annoncée incomplète.

## Ce que ce n'est pas
Pas un mod en soi ni un produit de l'éditeur du jeu.
Sans Balatro il ne sert à rien.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer : c'est de l'outillage de modding de jeu, sans usage en data ou en IA.

