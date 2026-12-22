---
schema: 1
depot: tukui-org/ElvUI
source_readme_sha: 497788c37a47fed5
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# tukui-org/ElvUI

> **Addon** qui remplace l'interface de World of Warcraft, destiné aux joueurs.

## Le problème
L'interface d'origine du jeu ne convient pas à tous les joueurs.
Le README ne détaille pas davantage le besoin.

## Ce que ça fait vraiment
Il est découpé en trois addons déclarés par des fichiers `.toc`.
`ElvUI` charge ses modules selon la version du jeu, en s'appuyant sur `ElvUI_Libraries`.
`ElvUI_Options` ajoute le panneau de réglages.

## Comment c'est branché
```mermaid
flowchart TD
  toc["ElvUI/ElvUI.toc"] --> game["ElvUI/Game"]
  toc --> loc["ElvUI/Locales"]
  game --> lgame["ElvUI_Libraries/Game"]
  ltoc["ElvUI_Libraries.toc"] --> lgame
  otoc["ElvUI_Options.toc"] --> ogame["ElvUI_Options/Game"]
  ogame --> game
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut le jeu World of Warcraft.
La licence existe mais n'est pas identifiée par GitHub : à lire avant toute réutilisation.

## Ce que ce n'est pas
Ce n'est pas un logiciel autonome : il ne fonctionne que dans le jeu.
Ce n'est pas une bibliothèque d'interface réutilisable ailleurs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est un addon de jeu en Lua, sans rapport avec la data ou le MLOps.

