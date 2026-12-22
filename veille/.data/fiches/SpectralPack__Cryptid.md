---
schema: 1
depot: SpectralPack/Cryptid
source_readme_sha: 19ca864efadaa5f0
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# SpectralPack/Cryptid

> **Mod déséquilibré** pour le jeu Balatro, ajoutant jokers et cartes aux joueurs qui veulent l'excès.

## Le problème
Une fois Balatro maîtrisé, le contenu d'origine peut lasser.

## Ce que ça fait vraiment
Ajoute jokers, cartes spectrales, bons et paquets définis dans `items`.
Les jeux d'options thématiques permettent d'activer ou désactiver des ajouts.
S'injecte dans le code du jeu avec des patchs lovely et nécessite Steamodded et Amulet.

## Comment c'est branché
```mermaid
flowchart TD
  JSON["Cryptid.json"] --> MAIN["Cryptid.lua"]
  CFG["config.lua"] --> MAIN
  MAIN --> ITEMS["items/"]
  MAIN --> LOV["lib/overrides.lua"]
  TOML["lovely/*.toml"] --> LOV
  ITEMS --> LOC["localization/"]
```

## Essayer
Aucune commande dans le README. On installe le mod comme Steamodded, dans `Mods/Cryptid`.

## Coût et pièges
Demande Balatro, Steamodded et Amulet. Éviter les dossiers imbriqués. Changer le système de nombres d'Amulet empêche de charger une partie en cours.

## Ce que ce n'est pas
Pas un jeu autonome ni un mod équilibré, c'est assumé. Les bugs de score infini viennent le plus souvent d'Amulet selon le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : loisir de jeu, sans rapport avec la data ou le MLOps.

