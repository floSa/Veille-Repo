---
schema: 1
depot: pulumi/pulumi-hugo
source_readme_sha: 4971f314bbe116af
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# pulumi/pulumi-hugo

> **Ancien module Hugo** du contenu de pulumi.com, archivé et déplacé dans pulumi/docs.

## Le problème
Le contenu rédigé à la main du site Pulumi devait être édité et prévisualisé à part.
Ce n'est plus le cas depuis la fusion dans pulumi/docs.

## Ce que ça fait vraiment
Contient docs, blog et parcours Learn Pulumi dans themes/default.
Le Makefile installe, sert, vérifie et nettoie.
Archivé en mai 2024 ; le README explique comment migrer les contributions en cours.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> SB["scripts/build.sh"]
  MK --> SE["scripts/ensure.sh"]
  MK --> LI["scripts/lint"]
  SB --> TH["themes/default"]
  CFG["config/_default/config.yml"] --> TH
  DC[".devcontainer"] --> MK
```

## Essayer
```bash
make ensure
make serve
make lint
```

## Coût et pièges
Go, Hugo, Node 18 et Yarn 1 requis. Toute contribution va désormais dans pulumi/docs.

## Ce que ce n'est pas
Ce n'est pas l'outil Pulumi.
Ce n'est pas le site complet : la documentation CLI et SDK est générée ailleurs.

## Alternatives
- pulumi/docs : le dépôt actif où le contenu a été déplacé.

## Pour toi
À ignorer : dépôt archivé, tout l'intérêt est passé dans pulumi/docs.

