---
schema: 1
depot: genomicsclass/labs
source_readme_sha: a26ab317a5ac9e57
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: surveiller
---

# genomicsclass/labs

> **Cours en R** d'analyse de données pour les sciences du vivant, de la statistique à la génomique.

## Le problème
Apprendre l'analyse de données biologiques haut débit demande statistiques et outils Bioconductor réunis.

## Ce que ça fait vraiment
Rassemble les fichiers Rmd du livre Data Analysis for the Life Sciences.
Couvre inférence, modèles linéaires, tests multiples, PCA, effets de lot et apprentissage.
Puis ateliers Bioconductor : RNA-seq, méthylation, ChIP-seq.

## Comment c'est branché
```mermaid
flowchart TD
  A2["inference/"] --> A3["linear/"]
  A4["matrixalg/"] --> A3
  A3 --> B1["advinference/"]
  B1 --> B2["highdim/"]
  B2 --> B3["batch/"]
  B1 --> C1["biocintro_5x/"]
```

## Essayer
Aucune commande documentée : lire http://genomicsclass.github.io/book/.

## Coût et pièges
Pour compiler les Rmd, installer les bibliothèques et jeux de données chunk par chunk ; aucune liste n'est fournie dans le README.

## Ce que ce n'est pas
Pas un paquet R ni un pipeline.
Contenu daté : dernier push début 2024.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À garder pour réviser statistiques et effets de lot, utiles au-delà de la biologie ; vérifiez les versions Bioconductor.

