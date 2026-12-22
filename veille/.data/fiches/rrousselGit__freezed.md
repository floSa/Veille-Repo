---
schema: 1
depot: rrousselGit/freezed
source_readme_sha: d9fc8d15747693ee
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# rrousselGit/freezed

> **Générateur de code Dart** pour les développeurs Flutter qui écrivent des classes de données.

## Le problème
Écrire à la main les classes de données Dart est répétitif.

## Ce que ça fait vraiment
`freezed_annotation` fournit les annotations.
`freezed` génère le code correspondant.
`freezed_lint` ajoute des règles d'analyse ; des benchmarks mesurent le générateur.

## Comment c'est branché
```mermaid
flowchart TD
  FZ["packages/freezed"] --> FA["freezed_annotation"]
  FL["freezed_lint"] --> FA
  BL["benchmarks/lib"] --> FZ
  BY["benchmarks/build.yaml"] --> FZ
  TR["resources/translations"] --> RD["README.md"]
```

## Essayer
Aucune commande documentée : le README racine ne fait que renvoyer vers `packages/freezed/README.md`.

## Coût et pièges
Gratuit à utiliser en pratique, mais aucune licence détectée au catalogue. Projet Dart : SDK Dart requis.

## Ce que ce n'est pas
Pas une bibliothèque d'exécution autonome : c'est de la génération de code.
Pas utilisable hors Dart.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil Dart et Flutter, hors d'une pile Python.

