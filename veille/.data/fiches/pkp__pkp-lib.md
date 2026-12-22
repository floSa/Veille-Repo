---
schema: 1
depot: pkp/pkp-lib
source_readme_sha: e091a2558a549056
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# pkp/pkp-lib

> **Bibliothèque commune** des applications d'édition scientifique PKP, pour leurs développeurs.

## Le problème
Plusieurs applications d'édition (revues, monographies, prépublications) partagent beaucoup de code.

## Ce que ça fait vraiment
Fournit le socle d'OJS, OCS, OMP, OPS et OHS, distribué dans `lib/pkp`.
Les requêtes passent par les pages, contrôleurs et `api/v1`, s'appuient sur `classes` et `schemas`.
Des plugins, des jobs (citations, DOI, ORCID) et des traductions l'étendent.
Les bugs de toutes les applications se déclarent ici.

## Comment c'est branché
```mermaid
flowchart TD
  pages["pages/"] --> ctrl["controllers/"]
  api["api/v1"] --> cls["classes/"]
  ctrl --> tpl["templates/"]
  cls --> sch["schemas/"]
  plug["plugins/"] --> cls
  jobs["jobs/"] --> cls
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Ne s'utilise pas seule : il faut une application PKP. PHP nécessaire.
Environ 1 390 tickets ouverts.

## Ce que ce n'est pas
Pas une application ni une bibliothèque généraliste.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : infrastructure d'édition en PHP ; n'intéresse un profil data que pour exploiter les données d'une revue OJS.

