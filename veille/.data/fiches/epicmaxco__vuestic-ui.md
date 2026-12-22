---
schema: 1
depot: epicmaxco/vuestic-ui
source_readme_sha: 528fc06043476db1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# epicmaxco/vuestic-ui

> **Bibliothèque de composants d'interface pour Vue 3**, pour les développeurs d'applications web.

## Le problème
Recréer boutons, formulaires et tableaux pour chaque application Vue prend un temps sans valeur métier.

## Ce que ça fait vraiment
Fournit des composants Vue 3, avec un générateur de projet Vite ou Nuxt.
Le monorepo ajoute un compilateur, une intégration formkit, la documentation et un bac à sable.
Un tableau de bord d'exemple, Vuestic Admin, l'utilise.

## Comment c'est branché
```mermaid
flowchart TD
  LERNA["lerna.json"] --> UI["packages/ui"]
  COMP["packages/compiler"] --> UI
  FK["packages/formkit"] --> UI
  DOCS["packages/docs"] --> UI
  CI[".circleci/config.yml"] --> CYP["cypress.json"]
  CYP --> UI
```

## Essayer
```bash
npm create vuestic@latest
```

## Coût et pièges
Gratuit, Node requis. Environ 530 tickets ouverts ; Epicmax vend du conseil autour de la bibliothèque.

## Ce que ce n'est pas
Pas un framework d'application ni un back-office prêt à l'emploi : Vuestic Admin est un projet distinct.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf si tu construis une interface Vue autour d'un modèle : sinon Streamlit ou équivalent couvre mieux ton besoin.

