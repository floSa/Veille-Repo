---
schema: 1
depot: Alex313031/thorium
source_readme_sha: e4d689901e5d1954
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Alex313031/thorium

> **Navigateur dérivé de Chromium, compilé avec des optimisations par profil de processeur.**

## Le problème
Les versions standard de Chromium ne sont pas optimisées pour chaque processeur et retirent des options.

## Ce que ça fait vraiment
Applique ses correctifs à Chromium stable et compile avec ThinLTO, PGO et SIMD.
Rétablit des contrôles d'onglets et de téléchargement, des codecs et Manifest V2.
Désactive par défaut Privacy Sandbox et préinstalle uBlock Origin sur les nouveaux profils.

## Comment c'est branché
```mermaid
flowchart TD
  A["get_repo.py"] --> B["setup.py"]
  B --> F["patch_scripts/series"]
  F --> E["other"]
  E --> G["src"]
  D["args.gn"] --> C["build.py"]
  G --> C
  C --> L["infra"]
```

## Essayer
Aucune commande documentée dans le README : voir `BUILDING.md` ou les binaires publiés.

## Coût et pièges
Gratuit sous BSD-3-Clause. Choisir le binaire adapté au processeur, sinon il ne démarre pas.

## Ce que ce n'est pas
Pas tout Chromium dans le dépôt.
La disponibilité des versions varie selon la plateforme, et les correctifs de sécurité dépendent d'un projet personnel.

## Alternatives
ungoogled-chromium, cromite : cités comme sources de correctifs, pour d'autres choix de vie privée.

## Pour toi
À ignorer : un navigateur maintenu par une personne pèse un risque de sécurité pour un gain non chiffré dans le README.

