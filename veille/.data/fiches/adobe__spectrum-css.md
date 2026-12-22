---
schema: 1
depot: adobe/spectrum-css
source_readme_sha: 62a774b5dc61c18c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé]
verdict: ignorer
---

# adobe/spectrum-css

> **L'implémentation CSS du design system Spectrum d'Adobe, pour développeurs front.**

## Le problème
Reproduire un design system à la main donne des composants incohérents et des thèmes à réécrire.
Les valeurs de couleur et d'échelle se dispersent.

## Ce que ça fait vraiment
Publie un paquet npm par composant, versionné séparément.
Les tokens deviennent des variables CSS, surchargeables par des propriétés `--mod`.
Gère contextes, échelles bureau et mobile, clair et sombre par classes.
CSS seul : aucune interactivité au-delà de ce que CSS permet.

## Comment c'est branché
```mermaid
flowchart TD
  TOK["tokens/utilities"] --> CUS["tokens/custom"]
  CUS --> COMP["components"]
  ICO["ui-icons"] --> COMP
  PL["plugins/postcss-add-theming-layer"] --> BLD["tasks/component-builder.js"]
  COMP --> BLD
  BLD --> BUN["tools/bundle"]
  COMP --> SB[".storybook"]
```

## Essayer
```bash
yarn add -DW @spectrum-css/tokens @spectrum-css/typography @spectrum-css/page @spectrum-css/icon @spectrum-css/button
```

## Coût et pièges
Gratuit, mais dépôt archivé en lecture seule.
Sans le paquet tokens, il faut définir soi-même les variables, sinon beaucoup de styles manquent.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de composants interactifs.
Plus de correctifs : le README renvoie vers Spectrum Web Components.

## Alternatives
- Spectrum Web Components : successeur indiqué, composants interactifs sur web components.

## Pour toi
À ignorer : projet archivé, donc aucun intérêt à bâtir une interface d'outil interne dessus.

