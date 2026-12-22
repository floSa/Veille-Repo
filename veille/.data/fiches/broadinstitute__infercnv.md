---
schema: 1
depot: broadinstitute/infercnv
source_readme_sha: 41c7856397706484
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# broadinstitute/infercnv

> **Paquet R** qui déduit les variations du nombre de copies depuis des données d'expression unicellulaire.

## Le problème
Distinguer les cellules tumorales exige de repérer les altérations chromosomiques.
Les données de séquençage unicellulaire ne les donnent pas directement.

## Ce que ça fait vraiment
Il compare les cellules tumorales à des références normales à partir d'une matrice d'expression.
Il normalise, réduit le bruit, cherche des sous-clones, applique un HMM ou un réseau bayésien.
Il produit des heatmaps et des objets Seurat.

## Comment c'est branché
```mermaid
flowchart TD
  EX["example/run.R"] --> INF["R/inferCNV.R"]
  INF --> NR["noise_reduction.R"]
  INF --> SUB["tumor_subclusters.R"]
  INF --> HMM["inferCNV_HMM.R"]
  HMM --> BN["inferCNV_BayesNet.R"]
  INF --> HEAT["inferCNV_heatmap.R"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au wiki.

## Coût et pièges
R requis ; le dépôt contient un Dockerfile et un flux WDL.
Le projet n'est plus pris en charge ; la résolution des sous-clusters doit être réglée pour éviter le sur-découpage.

## Ce que ce n'est pas
Ce n'est pas une mesure directe du génome : c'est une inférence.
Ce n'est plus un projet maintenu.

## Alternatives
- InferCNA : recommandé par les auteurs.
- navinlabcode/copykat : recommandé par les auteurs.
- kharchenkolab/numbat : recommandé par les auteurs.

## Pour toi
À ignorer pour un nouveau projet : ses propres auteurs renvoient vers CopyKAT ou Numbat.

