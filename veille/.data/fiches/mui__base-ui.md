---
schema: 1
depot: mui/base-ui
source_readme_sha: 8122d231cd78683c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# mui/base-ui

> **Composants React sans style** et accessibles, par les créateurs de Radix, Floating UI et Material UI.

## Le problème
Écrire soi-même des menus ou des dialogues accessibles est long, et les bibliothèques stylées imposent leur apparence.

## Ce que ça fait vraiment
Fournit des composants React sans style, à habiller avec son propre CSS.
Le code est un monorepo pnpm autour de `packages/react` et `packages/utils`.
Des tests de régression, de bout en bout et de lecteur d'écran l'accompagnent.

## Comment c'est branché
```mermaid
flowchart TD
  docs["docs/src"] --> react["packages/react"]
  react --> utils["packages/utils"]
  reg["test/regressions"] --> react
  sr["test/screen-reader"] --> react
  ex["examples/vite-css"] --> react
```

## Essayer
Aucune commande dans le README, qui renvoie à la documentation de Base UI.

## Coût et pièges
Gratuit, MIT. Tout le style est à écrire. 476 issues ouvertes.

## Ce que ce n'est pas
Pas un thème prêt à l'emploi comme Material UI.
Le README ne détaille ni les composants ni l'installation.

## Alternatives
Aucun dépôt alternatif proposé dans le README.

## Pour toi
À ignorer sauf si tu construis une interface React sur mesure pour une application de modèle ; pour une démo data, Streamlit ou Gradio vont plus vite.

