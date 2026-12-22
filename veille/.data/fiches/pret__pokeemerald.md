---
schema: 1
depot: pret/pokeemerald
source_readme_sha: 5ed60cb1aaa9ec6f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# pret/pokeemerald

> **Décompilation de Pokémon Émeraude** qui reconstruit la ROM Game Boy Advance d'origine.

## Le problème
Modifier ou étudier un jeu distribué en binaire est très difficile sans code source lisible.

## Ce que ça fait vraiment
Produit `pokeemerald.gba` avec une empreinte sha1 annoncée.
D'après le code : boucle de jeu, monde, scripts, rencontres, combats, stockage, sauvegarde et liaison.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.c"] --> O["overworld.c"]
  O --> S["script.c"]
  O --> W["wild_encounter.c"]
  S --> B["battle_setup.c"]
  W --> B
  B --> BM["battle_main.c"]
  BM --> P["pokemon.c"]
  M --> SV["save.c"]
```

## Essayer
Aucune commande dans le README ; voir INSTALL.md.

## Coût et pièges
Aucune licence déclarée et contenu d'un jeu commercial : risque juridique pour toute redistribution.

## Ce que ce n'est pas
Pas un jeu libre ni un émulateur. La réutilisation du code n'est autorisée par aucun texte du dépôt.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : intérêt de rétro-ingénierie et de modding, sans licence, donc rien à réemployer au travail.

