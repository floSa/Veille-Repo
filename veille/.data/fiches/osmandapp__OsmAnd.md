---
schema: 1
depot: osmandapp/OsmAnd
source_readme_sha: 71742d26ac3c8223
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# osmandapp/OsmAnd

> **Application mobile** de cartes et navigation hors ligne fondée sur les données OpenStreetMap.

## Le problème
La navigation en ligne coûte en données et cesse sans réseau.
Les cartes propriétaires ne se corrigent pas soi-même.

## Ce que ça fait vraiment
Affiche des cartes vectorielles stockées sur l'appareil et calcule des itinéraires voiture, vélo et piéton, avec guidage vocal.
Recherche d'adresses et de points d'intérêt, traces GPX, contribution à OSM.
Extensions par plugins et API.

## Comment c'est branché
```mermaid
flowchart TD
  OSA["OsmAnd/src"] --> JAV["OsmAnd-java/src"]
  OSA --> SHA["OsmAnd-shared/src"]
  TEL["OsmAnd-telegram"] --> API["OsmAnd-api"]
  API --> OSA
  PLG["plugins/Osmand-Nautical"] --> OSA
```

## Essayer
Aucune commande documentée ; l'application s'installe depuis les magasins, et la compilation est décrite sur le site.

## Coût et pièges
Version gratuite limitée à 16 fichiers de cartes et sans Wikipedia ; OsmAnd+ et Pro sont payants.
Licence non identifiée par GitHub : la vérifier avant réutilisation.

## Ce que ce n'est pas
Ce n'est pas un serveur de cartes ni un SDK de routage prêt à intégrer.
La qualité dépend de la couverture OpenStreetMap locale.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer pour le métier : bonne application grand public, mais rien à brancher dans un pipeline data.

