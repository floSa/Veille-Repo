---
schema: 1
depot: nuxt/ui
source_readme_sha: 7e3213de98e361a5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# nuxt/ui

> **Des composants Vue accessibles et typés** pour applications Nuxt ou Vite.

## Le problème
Construire formulaires, tableaux et fenêtres accessibles en Vue prend du temps et se fait souvent mal.

## Ce que ça fait vraiment
Composants bâtis sur Reka UI, Tailwind CSS et Tailwind Variants.
Fonctionne comme module Nuxt ou plugin Vite dans une application Vue.
Propose des gabarits, dont un chatbot avec historique persistant via le Vercel AI SDK et un tableau de bord.

## Comment c'est branché
```mermaid
flowchart TD
  nuxt["Nuxt et Vue"] --> plug["src/plugins"]
  plug --> comp["src/runtime/components"]
  compo["src/runtime/composables"] --> comp
  theme["src/theme"] --> comp
  loc["src/runtime/locale"] --> comp
  comp --> docs["docs et playground"]
```

## Essayer
```bash
npm install @nuxt/ui tailwindcss
```

## Coût et pièges
Gratuit. Demande un projet Vue et Tailwind ; la branche `v4` diffère des versions v2 et v3.

## Ce que ce n'est pas
Ce n'est pas utilisable en React ni en Python.
Les gabarits sont des points de départ, pas des produits finis.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : un bon choix si tu dois livrer une interface de chat ou de tableau de bord en Vue ; sinon Streamlit reste plus court.

