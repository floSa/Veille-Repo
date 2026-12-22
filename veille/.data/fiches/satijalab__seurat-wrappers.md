---
schema: 1
depot: satijalab/seurat-wrappers
source_readme_sha: fa14cae700b6ae01
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# satijalab/seurat-wrappers

> **Méthodes communautaires d'analyse de cellules uniques branchées sur Seurat, en R.**

## Le problème
Chaque méthode single-cell impose son propre format et ses conversions depuis un objet Seurat.

## Ce que ça fait vraiment
Enveloppe des méthodes externes (Monocle 3, Harmony, LIGER, fastMNN, ALRA, PaCMAP, vélocité ARN, etc.) pour les appliquer à des objets Seurat. Chacune a sa vignette.

## Comment c'est branché
```mermaid
flowchart TD
  SO["Objet Seurat"] --> FM["R/fast_mnn.R"]
  SO --> LG["R/liger.R"]
  SO --> M3["R/monocle3.R"]
  IT["R/internal.R"] --> FM
  FM --> VG["docs/fast_mnn.Rmd"]
  TV["test-vignettes.sh"] --> VG
```

## Essayer
```bash
# commande R, pas shell
remotes::install_github('satijalab/seurat-wrappers')
```

## Coût et pièges
Demande R et Seurat ; chaque méthode amène ses propres dépendances. Installation depuis GitHub, 110 issues ouvertes.

## Ce que ce n'est pas
Ne réimplémente pas les méthodes : il les appelle. Ce n'est pas Seurat lui-même.

## Alternatives
Aucune citée comme concurrente dans le README.

## Pour toi
À surveiller si tu fais de la bio-informatique single-cell en R ; sinon sans usage.

