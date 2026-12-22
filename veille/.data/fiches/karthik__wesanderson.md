---
schema: 1
depot: karthik/wesanderson
source_readme_sha: e6292e2fadd2d99b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# karthik/wesanderson

> **Palettes de couleurs R** inspirées des films de Wes Anderson, pour les graphiques.

## Le problème
Les palettes par défaut donnent des graphiques ternes et interchangeables.

## Ce que ça fait vraiment
Fournit `wes_palette` et des palettes nommées par film.
Propose un mode continu pour les dégradés.
S'emploie avec ggplot2 via `scale_fill_manual` ou `scale_fill_gradientn`.

## Comment c'est branché
```mermaid
flowchart TD
  A["R/colors.R"] --> B["R/wesanderson.R"]
  C["R/globals.R"] --> B
  B --> E["man/wes_palette.Rd"]
  D["data/heatmap.rda"] --> H["README.Rmd"]
  B --> H
```

## Essayer
```r
install.packages("wesanderson")
library("wesanderson")
names(wes_palettes)
```

## Coût et pièges
Gratuit ; licence à vérifier. Les palettes discrètes sont courtes.

## Ce que ce n'est pas
Pas une bibliothèque Python.
Le README ne documente aucune garantie d'accessibilité pour les daltoniens.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : purement esthétique et en R ; pour des figures lisibles, privilégiez des palettes validées pour le daltonisme.

