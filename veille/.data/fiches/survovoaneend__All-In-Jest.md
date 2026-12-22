---
schema: 1
depot: survovoaneend/All-In-Jest
source_readme_sha: 3818a4849d4e361b
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# survovoaneend/All-In-Jest

> **Gros mod Balatro** ajoutant jokers, decks, blinds et un nouveau type de cartes consommables.

## Le problème
Les joueurs de Balatro veulent beaucoup de contenu neuf proche de l'esprit du jeu de base.

## Ce que ça fait vraiment
Ajoute 600 jokers, 4 decks, 14 vouchers, 90 boss blinds, 42 tags et des cartes astrales.
Chaque élément Lua s'appuie sur des mécaniques communes dans `Utils`.
Des fichiers toml de lovely injectent les modifications dans le code du jeu.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["manifest.json"] --> JOK["Items/Jokers"]
  JOK --> UF["Utils/features"]
  BLD["Items/Blinds"] --> UF
  UF --> UH["Utils/hooks.lua"]
  UH --> LOV["lovely toml"]
  LOC["localization"] --> JOK
```

## Essayer
Aucune commande documentée ; le README renvoie au wiki.

## Coût et pièges
Il faut posséder Balatro. Des interactions rares peuvent encore produire des bugs. Aucune licence.

## Ce que ce n'est pas
Ce n'est pas un jeu autonome ni un produit officiel.
Les chiffres de contenu concernent la version 0.7.2 annoncée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : mod de jeu de cartes, sans application professionnelle.

