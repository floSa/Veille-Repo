---
schema: 1
depot: w3c/wcag
source_readme_sha: fa2a43e2fa8e43fa
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# w3c/wcag

> **Sources des règles d'accessibilité web WCAG 2**, avec leurs explications et techniques.

## Le problème
Rendre une interface accessible demande des critères précis et vérifiables, plus des exemples pour les appliquer.

## Ce que ça fait vraiment
Contient un fragment HTML par critère de succès et par définition, assemblés dans le document principal. Les pages « Understanding » et les techniques sont générées avec Eleventy et Liquid. Vérification orthographique par cspell.

## Comment c'est branché
```mermaid
flowchart TD
  SC["guidelines/sc"] --> GL["guidelines/index.html"]
  T["guidelines/terms"] --> GL
  U["understanding/"] --> CFG["eleventy.config.ts"]
  TQ["techniques/"] --> U
  CFG --> L["11ty/CustomLiquid.ts"]
  L --> INC["_includes/"]
```

## Essayer
```bash
git clone https://github.com/w3c/wcag.git
npm i
npm run cspell
```
La prévisualisation est décrite dans le README du build.

## Coût et pièges
Gratuit ; Node.js requis pour le build. Pour consulter les règles, la publication officielle du W3C suffit. Les brouillons du dépôt ne sont pas la norme publiée.

## Ce que ce n'est pas
Pas un outil de test automatique d'accessibilité. Ce n'est pas non plus WCAG 3 : le dépôt porte sur la série 2.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller comme référence : utile quand vous livrez un tableau de bord ou une interface de démo à des utilisateurs, sans rien à installer.

