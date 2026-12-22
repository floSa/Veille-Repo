---
schema: 1
depot: vuejs/create-vue
source_readme_sha: d76c406d11968980
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# vuejs/create-vue

> **Générateur de projets Vue** fondés sur Vite, pour développeurs front qui démarrent une application.

## Le problème
Configurer à la main Vite, TypeScript, le routeur et les tests d'un projet Vue prend du temps.

## Ce que ça fait vraiment
`index.ts` pose des questions ou lit des drapeaux comme `--typescript` ou `--router`.
`resolveFeatures` retient les options.
`renderTemplate` copie et fusionne les couches du dossier `template`.
Le reste est délégué à Vite.

## Comment c'est branché
```mermaid
flowchart TD
  C1["index.ts"] --> C2["resolveFeatures.ts"]
  C2 --> C3["renderTemplate.ts"]
  C3 --> C4["deepMerge.ts"]
  C3 --> T1["template/base"]
  C3 --> T3["template/config/router"]
```

## Essayer
```bash
npm create vue@latest
npm create vue@latest -- --help
npm create vue@legacy
```

## Coût et pièges
Ne pas omettre `@latest`, sinon npm peut utiliser une version en cache.
Vue 2 (`@legacy`) est en fin de vie.

## Ce que ce n'est pas
Pas un outil de build : il génère le projet puis s'efface.
Ce n'est pas le Vue CLI, fondé sur webpack.

## Alternatives
- Vue CLI : l'ancien outil fondé sur webpack, que le README propose de quitter.

## Pour toi
À ignorer : utile seulement pour créer une interface Vue, ce qui sort du coeur data et MLOps.

