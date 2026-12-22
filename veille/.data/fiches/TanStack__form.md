---
schema: 1
depot: TanStack/form
source_readme_sha: 4ea24afcde486757
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# TanStack/form

> **Gestion d'état de formulaires sans interface**, en TypeScript, pour plusieurs frameworks web.

## Le problème
Les formulaires complexes accumulent état, validations asynchrones et champs imbriqués difficiles à maintenir.

## Ce que ça fait vraiment
Un cœur commun, `form-core`, enveloppé par des adaptateurs React, Preact, Svelte, Angular et autres.
Validation synchrone ou asynchrone avec temporisation.
Champs imbriqués, typage complet.
L'affichage reste à ta charge.

## Comment c'est branché
```mermaid
flowchart TD
  RF["react-form"] --> FC["form-core"]
  SF["svelte-form"] --> FC
  AF["angular-form"] --> FC
  EX["examples react"] --> RF
  GEN["generate-docs.ts"] --> DOC["docs"]
  DOC --> FC
```

## Essayer
Aucune commande documentée dans le README : il renvoie à la documentation et à CONTRIBUTING.md.

## Coût et pièges
Gratuit (MIT). Il faut un projet front en JavaScript ou TypeScript.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de composants visuels ni un constructeur de formulaires sans code.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : brique de front-end, utile seulement si tu écris une vraie application web autour d'un modèle.

