---
schema: 1
depot: manga-download/hakuneko
source_readme_sha: 269c3631387af06c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# manga-download/hakuneko

> **Application de bureau** pour télécharger mangas et animés de sites web afin de lire hors ligne.

## Le problème
Lire sans connexion suppose de récupérer les chapitres un par un depuis des sites très différents.

## Ce que ça fait vraiment
Une coque applicative charge une interface web qui contient un connecteur par site. L'application télécharge chapitres et vidéos, avec une version portable sous Windows et des installeurs par système. Le projet se veut pour une consommation à la demande, pas pour l'aspiration massive.

## Comment c'est branché
```mermaid
flowchart TD
  CLA["CommandlineArgumentExtractor.js"] --> APJ["src/app/App.js"]
  CAC["CacheDirectoryManager.js"] --> APJ
  APJ --> IDX["src/web/index.html"]
  IDX --> CON["connecteurs de sites"]
  BAP["build-app.js"] --> RED["redist/"]
  TES["Connectors.e2e.js"] --> CON
```

## Essayer
Aucune commande documentée : télécharger l'installeur ou l'archive depuis les publications.

## Coût et pièges
Gratuit. Les connecteurs cassent quand un site change. La légalité du téléchargement dépend des sites sources et de ton droit local.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de contenus ni un service autorisé par les éditeurs. Ni API ni usage en masse prévus.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Loisir sans rapport avec la data ou l'IA, avec un risque de droit d'auteur.

