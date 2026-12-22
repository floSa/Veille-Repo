---
schema: 1
depot: lord-ruby/Entropy
source_readme_sha: 1f1415a47ce0206f
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# lord-ruby/Entropy

> **Mod Balatro** centré sur des consommables inversés, pour joueurs voulant étendre le jeu.

## Le problème
Le contenu de base de Balatro finit par se répéter.

## Ce que ça fait vraiment
Ajoute des jokers, des cartes inversées, des decks, stakes, tags et vouchers.
`lib/loader.lua` charge les définitions, des patchs lovely modifient le jeu et `compat/` branche d'autres mods.

## Comment c'est branché
```mermaid
flowchart TD
  LOV["lovely/core.toml"] --> ENT["Entropy.lua"]
  ENT --> LDR["lib/loader.lua"]
  LDR --> JOK["items/jokers"]
  LDR --> INV["items/inversions"]
  LDR --> COMP["compat/compat_loader.lua"]
  JOK --> LOC["localization/en-us.lua"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Il faut Balatro et la bibliothèque SpectralLib.

## Ce que ce n'est pas
Pas un mod fidèle au jeu d'origine : l'auteur le dit proche, mais chaotique.
L'installation n'est presque pas documentée.

## Alternatives
Non documenté.

## Pour toi
À ignorer : mod de jeu sans lien avec la data ou l'IA.

