---
schema: 1
depot: opengaming/osgameclones
source_readme_sha: 01043dbc41f22179
ecrite_le: 2026-12-22
nature: liste
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# opengaming/osgameclones

> Base de clones et remakes libres de jeux, pour joueurs et contributeurs.

## Le problème
Trouver une réimplémentation libre d'un ancien jeu demande de fouiller de nombreuses sources.

## Ce que ça fait vraiment
Les jeux et leurs originaux sont décrits dans des fichiers YAML validés par des schémas.
Un script génère le site osgameclones.com et un flux.
Les ajouts passent par formulaire ou pull request.

## Comment c'est branché
```mermaid
flowchart TD
  g["games/"] --> rnd["render.py"]
  o["originals/"] --> rnd
  sch["schema/games.yaml"] --> rnd
  tpl["templates/"] --> rnd
  rnd --> idx["index.html"]
  idx --> dk["Dockerfile"]
```

## Essayer
```bash
poetry install
make
make docker-build
make docker-run PORT=3000
```

## Coût et pièges
Gratuit ; Poetry requis, licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas une collection de jeux téléchargeables.
Le dépôt ne garantit pas l'état de chaque projet cité.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour le métier ; au mieux un petit exemple de YAML validé par schéma puis rendu en site statique.

