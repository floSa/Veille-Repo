---
schema: 1
depot: bioconda/bioconda-recipes
source_readme_sha: ac3ed67ffdf8d245
ecrite_le: 2026-12-22
nature: liste
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# bioconda/bioconda-recipes

> **Recettes** conda du canal Bioconda, pour installer des logiciels de bioinformatique sous Linux et macOS.

## Le problème
Installer les outils de bioinformatique à la main est fastidieux et peu reproductible.

## Ce que ça fait vraiment
Héberge des milliers de recettes dans `recipes/` (`meta.yaml`, `build.sh`). Des pipelines Azure et CircleCI construisent chaque proposition, et un job nocturne republie ce qui a échoué.

## Comment c'est branché
```mermaid
flowchart TD
  R["recipes/ meta.yaml build.sh"] --> A["azure-pipeline.yml"]
  M[".mergify.yml"] --> A
  A --> N["azure-pipeline-nightly.yml"]
  C[".circleci/config.yml"] --> N
  S["scripts/"] --> R
  G["GUIDELINES.md"] --> R
```

## Essayer
Aucune commande documentée dans le README : voir bioconda.github.io.

## Coût et pièges
Gratuit. Canaux Linux et macOS seulement ; certaines recettes restent en échec de construction.

## Ce que ce n'est pas
Pas un logiciel d'analyse ni un gestionnaire de paquets : ce sont les recettes, conda fait l'installation. La licence MIT couvre le dépôt, pas les logiciels empaquetés.

## Alternatives
non documenté

## Pour toi
À surveiller si tu touches à la génomique : c'est la source habituelle des environnements conda reproductibles en bioinformatique.

