---
schema: 1
depot: wgh136/PicaComic
source_readme_sha: 4498e99f4aa7192b
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# wgh136/PicaComic

> **Lecteur de bandes dessinées Flutter à sources multiples, obsolète et remplacé par venera.**

## Le problème
Les comics répartis sur plusieurs sites obligent à changer d'application.
Favoris et historique ne suivent pas.

## Ce que ça fait vraiment
Parcourt et lit en ligne depuis cinq sources annoncées, plus des sources personnalisées.
Télécharge, gère favoris et historique, synchronise par WebDAV.
Plusieurs sources intégrées visent des contenus pour adultes.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> EXP["explore_page.dart"]
  EXP --> CS["comic_source.dart"]
  CS --> PICA["picacg.dart"]
  PICA --> NET["methods.dart"]
  EXP --> RD["comic_reading_page.dart"]
  RD --> DL["download.dart"]
```

## Essayer
```bash
git clone https://github.com/wgh136/PicaComic
```

## Coût et pièges
Flutter à installer pour compiler.
Contenus de sources tierces aux droits incertains.

## Ce que ce n'est pas
Pas un projet maintenu.
Pas un client officiel des sites visés.

## Alternatives
- venera : le successeur désigné par l'auteur.

## Pour toi
À ignorer : archivé, loisir, sans apport pour la data ou le MLOps.

