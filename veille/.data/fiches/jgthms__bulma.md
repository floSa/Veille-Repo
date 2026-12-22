---
schema: 1
depot: jgthms/bulma
source_readme_sha: 84e8940d66410f72
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jgthms/bulma

> **Un framework CSS sans JavaScript, fondé sur Flexbox, pour styliser des pages web.**

## Le problème
Écrire une mise en page et des composants CSS à partir de rien prend du temps.

## Ce que ça fait vraiment
Il livre une seule feuille `bulma.css`, ou les sources Sass pour personnaliser les variables.
Les modules couvrent éléments, composants, formulaires et utilitaires.
Aucun JavaScript n'est inclus : la logique reste à l'application.

## Comment c'est branché
```mermaid
flowchart TD
  U["sass/utilities"] --> E["sass/elements"]
  U --> C["sass/components"]
  U --> F["sass/form"]
  E --> I["sass/_index.scss"]
  C --> I
  F --> I
  I --> O["css/bulma.css"]
```

## Essayer
```bash
npm install bulma
yarn add bulma
```

## Coût et pièges
Gratuit. Les interactions (menus, modales) sont à coder ou à prendre dans un projet tiers.

## Ce que ce n'est pas
Pas une bibliothèque de composants interactifs.
Les projets liés du README ne sont pas tous maintenus.

## Alternatives
- Buefy : composants Vue.js construits sur Bulma.
- Blazorise : composants Blazor avec support de Bulma.

## Pour toi
À ignorer : utile pour habiller vite une page interne, mais une interface de démo Python s'en passe.

