---
schema: 1
depot: cole-trapnell-lab/monocle3
source_readme_sha: 1176a268da10464d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# cole-trapnell-lab/monocle3

> **Boîte à outils R** d'analyse de RNA-Seq en cellule unique, pour biologistes et bio-informaticiens.

## Le problème
Regrouper des milliers de cellules et reconstruire leurs trajectoires de différenciation exige des méthodes spécialisées.

## Ce que ça fait vraiment
Charge les données, prétraite, réduit la dimension, regroupe les cellules, cherche les marqueurs, apprend les trajectoires et les trace.
Avec BPCells, la matrice de comptage peut rester sur disque pour traiter des jeux plus gros.

## Comment c'est branché
```mermaid
flowchart TD
  IO["load_cellranger_data.R"] --> PP["preprocess_cds.R"]
  PP --> RD["reduce_dimensions.R"]
  RD --> CC["cluster_cells.R"]
  CC --> LG["learn_graph.R"]
  LG --> VIS["plotting.R"]
  CPP["src/clustering.cpp"] --> CC
```

## Essayer
```bash
remotes::install_github("bnprks/BPCells/r")
```
Commande R ; le reste de l'installation est sur le site du projet.

## Coût et pièges
Gratuit ; R, des paquets Bioconductor et CRAN et la bibliothèque HDF5 sont requis. En mémoire par défaut, les gros jeux demandent beaucoup de RAM.

## Ce que ce n'est pas
Pas un outil Python ni un pipeline d'alignement des lectures.
Changer la matrice BPCells impose de mettre à jour aussi sa copie en ordre par lignes.

## Alternatives
- Aucune citée dans le README.

## Pour toi
À surveiller : pertinent seulement si tu touches à la bio-informatique cellulaire ; ses choix de stockage sur disque valent le coup d'oeil.

