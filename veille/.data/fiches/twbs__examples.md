---
schema: 1
depot: twbs/examples
source_readme_sha: 39f3bf620eeca983
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# twbs/examples

> **Exemples d'intégration** de Bootstrap avec bundlers et frameworks, pour développeurs web.

## Le problème
Brancher Bootstrap avec Sass, un bundler ou Vue demande de la configuration répétitive. Un projet de départ qui fonctionne fait gagner ce temps.

## Ce que ça fait vraiment
Chaque dossier est un exemple autonome : CDN, Sass et JS, ESM avec shim, modes de couleur, police d'icônes, Parcel, Vite, Vue, Webpack, PurgeCSS. Un script construit les prévisualisations publiées via Netlify.

## Comment c'est branché
```mermaid
flowchart TD
  A["starter/index.html"] --> B["sass-js/package.json"]
  B --> C["sass-js-esm/scss/styles.scss"]
  C --> D["vite/vite.config.js"]
  C --> E["webpack/webpack.config.js"]
  D --> G["vue/src/js/App.vue"]
  J["scripts/build-preview.mjs"] --> K["netlify.toml"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. La branche principale cible Bootstrap v6 alpha ; pour Bootstrap 5, prendre la branche `v5-dev`. L'exemple React est temporairement absent.

## Ce que ce n'est pas
Ce n'est pas Bootstrap lui-même, ni un kit de composants métier. Basés sur une alpha, ces exemples peuvent changer sans préavis.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf besoin d'un habillage web pour un prototype : ce sont des gabarits front sans lien avec la data ou le ML.

