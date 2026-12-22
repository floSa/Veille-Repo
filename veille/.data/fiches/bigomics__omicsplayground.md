---
schema: 1
depot: bigomics/omicsplayground
source_readme_sha: 4b3513954e39e4d5
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# bigomics/omicsplayground

> **Plateforme R/Shiny** pour explorer des données omiques sans coder, destinée aux biologistes.

## Le problème
Les biologistes dépendent d'un bioinformaticien pour visualiser et analyser leurs données.

## Ce que ça fait vraiment
Une préparation hors ligne filtre, normalise et précalcule des fichiers pgx.
Une interface Shiny, en mode Basic ou Expert, charge des tableaux par module : voies, WGCNA, MOFA.
Des données d'exemple sont incluses et un upload permet d'analyser les siennes.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/pgxcreate_op.R"] --> DAT["data/ fichiers pgx"]
  SCR["tools/scripts"] --> DAT
  DAT --> APP["components/app Shiny"]
  ETC["etc/DEFAULTS.yml"] --> APP
  APP --> PATH["board.pathway"]
  APP --> WG["board.wgcna"]
  DOC["docker/Dockerfile"] --> APP
```

## Essayer
```bash
docker pull bigomics/omicsplayground
docker run --rm -p 4000:3838 bigomics/omicsplayground
```

## Coût et pièges
L'image demande 5 à 8 Go de disque. L'installation depuis les sources impose R, des paquets maison et un Python via reticulate.

## Ce que ce n'est pas
Ce n'est pas un pipeline de traitement des lectures brutes.
La licence n'est pas identifiée par GitHub : la lire avant un usage commercial.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu touches à la bio-informatique : bon exemple de calcul précalculé puis servi par Shiny, licence à clarifier.

