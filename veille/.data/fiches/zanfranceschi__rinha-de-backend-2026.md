---
schema: 1
depot: zanfranceschi/rinha-de-backend-2026
source_readme_sha: c7aad5e05cef6b86
ecrite_le: 2026-12-22
nature: doc
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: surveiller
---

# zanfranceschi/rinha-de-backend-2026

> **Concours clos de backend sous contraintes : détection de fraude par recherche vectorielle.**

## Le problème
Il est rare de comparer des architectures de service sous les mêmes limites de CPU et de mémoire.

## Ce que ça fait vraiment
Décrit le défi et ses règles dans `docs`.
Un générateur C produit les données de référence, des scripts k6 mesurent les solutions.
Les participants se déclarent par un fichier JSON.

## Comment c'est branché
```mermaid
flowchart TD
  DG["data-generator/main.c"] --> RE["references.json.gz"]
  RE --> DC["test/docker-compose.yml"]
  MC["mcc_risk.json"] --> DC
  PJ["participants JSON"] --> DC
  DC --> K6["test/test.js - k6"]
```

## Essayer
Aucune commande documentée dans le README : voir `docs/en/README.md`.

## Coût et pièges
Gratuit. L'édition est close et les résultats sont publiés sur rinhadebackend.com.br.

## Ce que ce n'est pas
Ce n'est pas une solution de détection de fraude : c'est un énoncé et un banc de test. Sans licence déclarée, la réutilisation n'est pas cadrée.

## Alternatives
Les éditions précédentes (2023, 2024, 2025) sont citées, sur d'autres thèmes.

## Pour toi
À surveiller : un banc reproductible de recherche vectorielle sous contraintes est instructif pour du service de modèles.

