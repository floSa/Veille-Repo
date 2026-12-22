---
schema: 1
depot: JACoders/OpenJK
source_readme_sha: 617c291db3e826a6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# JACoders/OpenJK

> Moteur communautaire maintenant Jedi Academy et Jedi Outcast, compatible avec les mods.

## Le problème
Les moteurs d'origine sont instables et limités aux anciennes plateformes.

## Ce que ça fait vraiment
Corrige des bogues, améliore les performances et ajoute x86_64, Arm, Apple Silicon.
Trois bases de code : multijoueur, solo Academy, Outcast.
Sert de base à de nouveaux mods, sans changer le gameplay.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> CG["codemp/game"]
  CM --> SG["code/game"]
  CG --> SH["shared/"]
  SG --> SH
  J["codeJK2"] --> SH
  SH --> LIB["lib/"]
```

## Essayer
```bash
brew install sdl2
```

## Coût et pièges
Il faut posséder Jedi Academy (Steam, Amazon, GOG). Extraire le build dans GameData/.

## Ce que ce n'est pas
Pas le jeu : les données ne sont pas fournies. Pas de nouvelles grandes fonctions.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : jeu vidéo rétro, hors périmètre.

