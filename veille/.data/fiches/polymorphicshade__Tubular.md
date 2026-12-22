---
schema: 1
depot: polymorphicshade/Tubular
source_readme_sha: 576e8c410e711a22
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé, matière insuffisante]
verdict: ignorer
---

# polymorphicshade/Tubular

> Lecteur vidéo Android abandonné par son auteur, qui renvoie vers d'autres projets.

## Le problème
non documenté dans le README actuel.

## Ce que ça fait vraiment
Le code décrit un client Android de lecture vidéo.
Le README annonce l'arrêt du projet faute de temps.
Le dépôt est archivé.

## Comment c'est branché
```mermaid
flowchart TD
  root["build.gradle.kts"] --> mod["app/build.gradle.kts"]
  mod --> src["app/src"]
  src --> sch["app/schemas"]
  chk["checkstyle/"] --> src
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit ; plus aucune correction à attendre, ce qui compte pour un lecteur dépendant de services en ligne.

## Ce que ce n'est pas
Pas un projet maintenu.
Pas une base recommandée pour démarrer.

## Alternatives
- InfinityLoop1308/PipePipe : projet que l'auteur recommande à la place.
- Morphe : autre solution citée par l'auteur.

## Pour toi
À ignorer : abandonné, archivé et hors du champ data ou IA.

