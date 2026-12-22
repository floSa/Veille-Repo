---
schema: 1
depot: cynkra/constructive
source_readme_sha: 8304293ff8b176bf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# cynkra/constructive

> **Paquet R qui génère le code lisible permettant de recréer un objet existant.**

## Le problème
`dput()` et `deparse()` produisent un code illisible pour les facteurs, dates ou tableaux groupés.

## Ce que ça fait vraiment
`construct()` utilise les constructeurs idiomatiques (`factor`, `as.Date`, `data.frame`).
Options `opts_*()` pour choisir la forme ; `construct_diff()` compare deux objets.
Extensible à de nouvelles classes.

## Comment c'est branché
```mermaid
flowchart TD
  I["new_class_template.R"] --> R["R/ constructeurs"]
  R --> C["constructive.cpp"]
  R --> M["man/"]
  M --> P["_pkgdown.yml"]
  V["vignettes"] --> P
  T["tests/testthat"] --> R
```

## Essayer
```bash
Rscript -e "install.packages('constructive')"
```
La commande enveloppe l'appel R du README.

## Coût et pièges
Gratuit ; licence à vérifier. Demande R.
Les environnements reconstruits par adresse mémoire ne sont pas reproductibles d'une session à l'autre.

## Ce que ce n'est pas
Pas un format de sérialisation : la fidélité parfaite n'est pas garantie pour les environnements et pointeurs externes.
Rien pour Python.

## Alternatives
Aucun dépôt nommé ; le README compare seulement à `dput()` et `waldo::compare()`.

## Pour toi
Surveiller si tu fais du R : pratique pour des exemples reproductibles et des tests instantanés ; sans objet en Python pur.

