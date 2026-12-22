---
schema: 1
depot: satijalab/seurat
source_readme_sha: c877fa7280f64fd3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# satijalab/seurat

> **Boîte à outils R pour analyser des données de génomique sur cellules uniques.**

## Le problème
Les matrices d'expression par cellule sont grandes et bruitées.
Prétraiter, intégrer et regrouper demande des méthodes dédiées.

## Ce que ça fait vraiment
Fonctions R de prétraitement, réduction de dimension, regroupement, intégration et expression différentielle.
Calculs lourds en C++ via Rcpp.
La version 5 ajoute l'analyse spatiale, multimodale et à grande échelle, en restant rétrocompatible.

## Comment c'est branché
```mermaid
flowchart TD
  user["Session R"] --> api["R/"]
  api --> pre["preprocessing.R"]
  api --> clu["clustering.R"]
  api --> intg["integration.R"]
  api --> rcpp["RcppExports.R"]
  rcpp --> cpp["src/*.cpp"]
```

## Essayer
Aucune commande documentée : installation et tutoriels sont sur satijalab.org/seurat.

## Coût et pièges
Gratuit ; il faut R, et la mémoire dépend de la taille des jeux de données.
La licence n'est pas identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas un paquet Python.
Ce n'est pas un pipeline à partir des lectures brutes de séquençage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : référence à connaître si une mission touche à la biologie cellulaire, sinon trop spécialisée.

