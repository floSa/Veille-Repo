---
schema: 1
depot: bcgov/bcdata
source_readme_sha: a276f0ea3243d455
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# bcgov/bcdata

> **Paquet R** pour chercher et récupérer les données du catalogue de Colombie-Britannique.

## Le problème
Télécharger à la main des données ouvertes, dont des couches géographiques, est lent.

## Ce que ça fait vraiment
Recherche, facettes, fiche d'enregistrement et lecture de la plupart des types de fichiers.
Requêtes spatiales WFS avec des verbes dplyr traduits en CQL, exécutées à la collecte.
Clé `BCDC_KEY` facultative pour les éditeurs autorisés.

## Comment c'est branché
```mermaid
flowchart TD
S["bcdc_search.R"] --> G["get_data.R"]
G --> W["bcdc-web-services.R"]
W --> F["utils-filter.R"]
F --> C["cql-translator.R"]
C --> CO["utils-collect.R"]
```

## Essayer
```bash
Rscript -e 'install.packages("bcdata")'
```

## Coût et pièges
R requis.
Un zip contenant plusieurs fichiers ou un format non géré fait échouer la lecture.

## Ce que ce n'est pas
Ne couvre que le catalogue de Colombie-Britannique.
Pas un paquet Python.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf données canadiennes en R ; la traduction dplyr vers CQL reste une idée de conception intéressante.

