---
schema: 1
depot: Tencent/tdesign
source_readme_sha: 46a3b2e1a397600d
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Tencent/tdesign

> Dépôt principal du système de design de Tencent et de sa documentation, pour équipes front.

## Le problème
Garder une cohérence visuelle entre produits et technologies différentes.

## Ce que ça fait vraiment
Contient le site de documentation, des web components partagés et un générateur de thèmes.
Les composants vivent dans des dépôts séparés : Vue, React, mobile, Flutter, mini-programmes WeChat.
Ressources de design pour Figma, Sketch et Adobe XD.

## Comment c'est branché
```mermaid
flowchart TD
  D1["docs"] --> S4["site/plugins/tdoc"]
  S4 --> S3["site/src/pages"]
  S2["routes.ts"] --> S3
  S3 --> C3["site-components main.ts"]
  T1["generator.vue"] --> T2["color-panel et font-panel"]
  T2 --> T3["common/themes"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, MIT. Pour coder, il faut aller vers le dépôt de composants adapté.

## Ce que ce n'est pas
Pas la bibliothèque de composants elle-même.
Pas une dépendance à installer depuis ce dépôt.

## Alternatives
- tdesign-react : pour les composants React.
- tdesign-vue-next : pour les composants Vue 3.

## Pour toi
À ignorer : design d'interface, qui ne sert ni la donnée ni les modèles.

