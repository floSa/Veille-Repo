---
schema: 1
depot: csstools/postcss-plugins
source_readme_sha: 362af6ef1f6f977a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# csstools/postcss-plugins

> Monodépôt de plugins PostCSS qui rendent le CSS récent compatible avec les anciens navigateurs.

## Le problème
Les nouvelles fonctions CSS ne sont pas comprises partout, et les réécrire à la main est fastidieux.

## Ce que ça fait vraiment
Il fournit tokenizer et analyseurs CSS, utilitaires, plugins de transformation, plugins Stylelint et outils en ligne de commande. `postcss-preset-env` les assemble en un seul plugin configurable.

## Comment c'est branché
```mermaid
flowchart TD
  TOK["css-tokenizer"] --> PAR["css-parser-algorithms"]
  PAR --> MQ["media-query-list-parser"]
  PAR --> CALC["css-calc"]
  MQ --> PL["plugins/"]
  CALC --> PL
  PL --> PK["postcss-preset-env"]
  E2E["e2e"] --> PK
```

## Essayer
```js
const postcssPresetEnv = require('postcss-preset-env');
```
Aucune commande shell documentée : installer `postcss-preset-env` depuis npm puis l'ajouter à la configuration.

## Coût et pièges
Gratuit, MIT-0. Retirer autoprefixer, déjà inclus dans le preset.

## Ce que ce n'est pas
Ce n'est pas un préprocesseur comme un langage à part, et toutes les fonctions CSS ne peuvent pas être émulées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outillage front-end, rien à en tirer en data ou MLOps.

