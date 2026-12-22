---
schema: 1
depot: SAP/styleguides
source_readme_sha: 00f2f7c3fd05a43a
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# SAP/styleguides

> **Guides** de style de code de SAP, principalement pour les développeurs ABAP.

## Le problème
Un même résultat s'écrit de multiples façons, avec une lisibilité et une robustesse très inégales.

## Ce que ça fait vraiment
Rassemble Clean ABAP et un guide de revue de code ABAP.
Clean ABAP existe en plusieurs langues, dont le français, avec fiche mémo et sous-sections.
Les guides évoluent en continu, sans version publiée, et leur application est facultative.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> C["CleanABAP.md"]
  R --> V["ABAPCodeReview.md"]
  C --> FR["CleanABAP_fr.md"]
  C --> CS["CheatSheet.md"]
  C --> S["sub-sections"]
  S --> E["Exceptions.md"]
```

## Essayer
Aucune commande documentée. Lire les guides sur GitHub.

## Coût et pièges
Gratuit. Le README annonce une réutilisation libre, même commerciale, avec attribution et mention des changements.

## Ce que ce n'est pas
Pas un linter ni une règle imposée.
Rien sur Python ou SQL analytique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors environnement SAP : les conseils visent ABAP, pas Python ni les pipelines data.

