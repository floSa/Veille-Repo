---
schema: 1
depot: Bioconductor/BiocStickers
source_readme_sha: 10d0695c1d681cc7
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Bioconductor/BiocStickers

> **Collection d'autocollants** hexagonaux des paquets et événements Bioconductor.

## Le problème
Les visuels des paquets sont dispersés et de formats hétérogènes.

## Ce que ça fait vraiment
Range un dossier par paquet avec image, README et parfois le script R ou le dessin source.
Fournit des gabarits GIMP et Inkscape et un tutoriel.
Fixe des règles : taille, résolution, transparence, licence.

## Comment c'est branché
```mermaid
flowchart TD
  CT["CONTRIBUTING.md"] --> RM["README.md"]
  RM --> DE["DESeq2"]
  RM --> GR["GenomicRanges"]
  RM --> EV["events"]
  TP["gimp_template.xcf"] --> DE
  TU["Tutorial"] --> TP
```

## Essayer
Aucune commande documentée.

## Coût et pièges
La licence varie par autocollant ; CC0 s'applique à défaut d'après le README.
Fichiers limités à 500 Ko.

## Ce que ce n'est pas
Pas un paquet R ni un outil d'analyse.
Pas de génération automatique ici.

## Alternatives
- hexSticker : paquet R pour créer son autocollant par code.

## Pour toi
Ignorer : des images de communauté, rien pour un travail data ou IA.

