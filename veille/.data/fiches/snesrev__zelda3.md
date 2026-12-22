---
schema: 1
depot: snesrev/zelda3
source_readme_sha: 70cc5dbd992b896f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# snesrev/zelda3

> **Réécriture en C** de Zelda A Link to the Past, pour joueurs et curieux de rétro-ingénierie.

## Le problème
Le jeu original n'existe qu'en code machine SNES, difficile à lire, modifier ou porter.

## Ce que ça fait vraiment
Réimplémente tout le jeu en 70 à 80 kLOC de C, jouable de bout en bout. Ajoute écran large, shaders, sauvegardes rejouables et corrections de bugs. Peut exécuter en parallèle le code original et comparer la RAM à chaque image.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.c"] --> P["src/player.c"]
  M --> D["src/dungeon.c"]
  M --> O["src/overworld.c"]
  M --> S["snes/snes.c"]
  S --> V["snes/ppu.c"]
  S --> A["snes/dsp.c"]
  C["src/config.c"] --> M
```

## Essayer
Le README documente des scripts Windows (`extract_assets.bat`, `run_with_tcc.bat`) ; seule commande d'usage :
```bash
./zelda3
```

## Coût et pièges
Une ROM USA du jeu est à fournir pour extraire les ressources. Compilation maison obligatoire, avec Python, TCC et SDL2 sous Windows.

## Ce que ce n'est pas
Pas un jeu prêt à télécharger ni libre de droits sur ses ressources. La licence n'est pas identifiée par GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour le travail : seule la comparaison d'état image par image est une idée transposable à la validation d'une réécriture.

