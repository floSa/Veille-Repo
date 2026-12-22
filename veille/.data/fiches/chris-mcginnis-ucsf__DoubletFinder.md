---
schema: 1
depot: chris-mcginnis-ucsf/DoubletFinder
source_readme_sha: f0a433ca3be69fd3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# chris-mcginnis-ucsf/DoubletFinder

> Paquet R qui détecte les doublets dans des données de séquençage ARN unicellulaire.

## Le problème
Deux cellules capturées ensemble passent pour une seule et faussent les analyses.

## Ce que ça fait vraiment
Génère des doublets artificiels, les fusionne aux données, fait une ACP puis calcule la part de voisins artificiels (pANN).
Classe les cellules selon le nombre de doublets attendu.
Choisit pK par balayage et coefficient de bimodalité, sur un objet Seurat prétraité.

## Comment c'est branché
```mermaid
flowchart TD
  S["Objet Seurat"] --> D["doubletFinder.R"]
  S --> P["paramSweep.R"]
  P --> SU["summarizeSweep.R"]
  SU --> K["find.pK.R"]
  H["modelHomotypic.R"] --> D
  K --> D
  D --> OUT["Objet Seurat annoté"]
```

## Essayer
```bash
Rscript -e "remotes::install_github('chris-mcginnis-ucsf/DoubletFinder', force = TRUE)"
```

## Coût et pièges
Il faut R et Seurat ; pK se règle pour chaque jeu de données. Ne pas l'appliquer à des échantillons distincts agrégés.

## Ce que ce n'est pas
Il ne repère guère les doublets homotypiques, et ses performances baissent sur des données transcriptionnellement homogènes. Aucune licence déclarée.

## Alternatives
- Scrublet : en Python.
- scDblFinder : autre option en R.
- Solo : approche par apprentissage profond semi-supervisé.

## Pour toi
À ignorer sauf mission en bio-informatique unicellulaire : l'outil est très spécialisé et sans licence.

