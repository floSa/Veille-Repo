---
schema: 1
depot: NsCDE/NsCDE
source_readme_sha: 8f71bc94514c1cff
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# NsCDE/NsCDE

> Environnement de bureau rétro au style CDE, bâti sur FVWM, pour utilisateurs Unix.

## Le problème
Les bureaux modernes ne conviennent pas à ceux qui regrettent le CDE, lui-même vieilli.

## Ce que ça fait vraiment
Configure FVWM avec des programmes FvwmScript, des scripts Python et Korn Shell.
Fournit thèmes GTK et Qt, icônes, palettes et fonds pour unifier l'apparence.
S'installe par défaut dans /usr/local, avec réglages dans ~/.NsCDE.

## Comment c'est branché
```mermaid
flowchart TD
  CF["configure.ac"] --> MK["Makefile.am"]
  MK --> BIN["bin/nscde"]
  XDG["xdg/"] --> BIN
  BIN --> LIB["lib/scripts, lib/python"]
  LIB --> FM["lib/fvwm-modules"]
  TOOLS["nscde_tools"] --> LIB
  PAL["data/palettes"] --> TOOLS
```

## Essayer
Aucune commande d'installation documentée dans l'extrait ; la documentation est sous share/doc/NsCDE/.

## Coût et pièges
Unix avec X11. L'auteur indique une longue pause et des thèmes Firefox et Thunderbird qui ne collent plus.

## Ce que ce n'est pas
Pas destiné aux débutants ni au grand public, selon l'auteur.

## Alternatives
Aucun dépôt nommé dans le README.

## Pour toi
À ignorer : personnalisation de bureau, sans lien avec ton métier.

