---
schema: 1
depot: sindresorhus/type-fest
source_readme_sha: 3100948597e4e94e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# sindresorhus/type-fest

> **Collection de types utilitaires** TypeScript, pour développeurs qui veulent éviter de les réécrire.

## Le problème
TypeScript manque de nombreux types courants, réécrits de projet en projet.

## Ce que ça fait vraiment
Fournit des types pour fusionner, rendre optionnel ou en lecture seule, manipuler chaînes, tableaux et JSON.
Chaque type vit dans son fichier, réexporté par `index.d.ts`, avec ses tests de types.
On peut l'ajouter en dépendance ou copier les types voulus.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.d.ts"] --> SRC["source/*.d.ts"]
  SRC --> INT["source/internal"]
  TD["test-d"] --> SRC
  LP["lint-processors"] --> LR["lint-rules"]
  LR --> SRC
```

## Essayer
```bash
npm install type-fest
```

## Coût et pièges
Gratuit, CC0. Exige TypeScript 6 ou plus, ESM, `strict` et `exactOptionalPropertyTypes`.

## Ce que ce n'est pas
Pas de code à l'exécution : uniquement des types.
Ne valide aucune donnée reçue.

## Alternatives
- ts-extras : du même auteur, fournit les fonctions d'exécution associées à certains types.

## Pour toi
À ignorer si tu travailles en Python, car ces types n'ont d'effet que dans un projet TypeScript ; utile le jour où tu écris un front.

