---
schema: 1
depot: InertSteak/Pokermon
source_readme_sha: b814e1fff49db323
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# InertSteak/Pokermon

> **Mod de contenu** pour Balatro ajoutant des jokers inspirés de Pokémon, pour les joueurs.

## Le problème
Le jeu de base propose un nombre fini de jokers ; les amateurs veulent du contenu nouveau.

## Ce que ça fait vraiment
Ajoute plus de 439 jokers et d'autres éléments, avec une option pour ne jouer qu'avec les jokers Pokémon.
`pokermon.lua` charge les définitions via `setup.lua`.
Des fonctions gèrent évolutions et énergie ; les fichiers lovely injectent le code dans le jeu.
Des artistes invités peuvent proposer des sprites.

## Comment c'est branché
```mermaid
flowchart TD
  PM["pokermon.lua"] --> ST["setup.lua"]
  ST --> PJ["pokemon/pokejokers_01.lua"]
  ST --> BL["blinds/pokebossblind.lua"]
  PJ --> PF["functions/pokefunctions.lua"]
  LV["lovely/gameplay_functions.toml"] --> PF
  LC["localization/en-us.lua"] --> PJ
```

## Essayer
Aucune commande : télécharger le zip et le placer dans `Mods\Pokermon`.

## Coût et pièges
Balatro, Lovely et Steamodded requis. Les releases peuvent être en retard sur le code.
Désactiver le lissage des pixels si le chargement pose problème.

## Ce que ce n'est pas
Pas un jeu autonome ni un produit officiel Pokémon.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : contenu de jeu vidéo, sans lien avec la data ou l'IA.

