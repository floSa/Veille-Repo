---
schema: 1
depot: unovue/inspira-ui
source_readme_sha: 3cb9354112fd9b21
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

# unovue/inspira-ui

> **Collection de composants** animés pour Vue et Nuxt, à copier et adapter à son projet.

## Le problème
Les composants visuels soignés existent surtout pour React, pas pour Vue.

## Ce que ça fait vraiment
Propose des composants Vue inspirés d'Aceternity UI et Magic UI, plus des créations propres.
On choisit et adapte chaque composant au lieu d'installer une bibliothèque complète.
Le site Nuxt documente en anglais, français et chinois.
Un script génère le registre des composants.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["nuxt.config.ts"] --> PAGES["app/pages"]
  PAGES --> COMP["app/components"]
  COMP --> COMPOS["app/composables"]
  CONTENT["content/fr"] --> PAGES
  BUILD["build-registry.mts"] --> REG["registry/index.ts"]
  COMP --> REG
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation en ligne.

## Coût et pièges
Gratuit, sous MIT. Il faut un projet Vue ou Nuxt. Le code copié est ensuite à maintenir toi-même.

## Ce que ce n'est pas
Ce n'est pas un kit d'interface complet avec formulaires et tableaux. Ce n'est pas utilisable avec React.

## Alternatives
Aucun dépôt nommé avec son chemin dans le README, qui cite Aceternity UI, Magic UI et shadcn-vue comme inspirations.

## Pour toi
À ignorer sauf si tu habilles une démo de modèle en Vue ; pour un prototype data, un outil comme une page simple suffit.

