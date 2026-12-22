---
schema: 1
depot: module-federation/core
source_readme_sha: 707d909fd7b6fb98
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

# module-federation/core

> **Outillage JavaScript** pour partager des modules entre applications web, pour architectures micro-frontend.

## Le problème
Découper une grosse application web force à dupliquer le code ou à tout redéployer ensemble.

## Ce que ça fait vraiment
Exporte, charge à l'exécution et mutualise des dépendances entre applications.
Ajoute au mécanisme de webpack 5 un runtime, des greffons, un manifeste, des types dynamiques et une extension Chrome.

## Comment c'est branché
```mermaid
flowchart TD
  T["nx et turbo.json"] --> EN["packages/enhanced"]
  EN --> RC["packages/runtime-core"]
  BR["packages/bridge"] --> RC
  DTS["packages/dts-plugin"] --> EN
  MT["packages/metro-core"] --> RC
  DEMO["apps/runtime-demo"] --> RC
```

## Essayer
Aucune commande dans le README, qui renvoie au Quick Start du site.

## Coût et pièges
Gratuit sous MIT. Ajoute de la complexité de build et de gestion de versions partagées.

## Ce que ce n'est pas
Ce n'est pas un framework d'interface ni un gain pour une petite application.

## Alternatives
Aucune nommée dans le README hormis la fédération intégrée à webpack 5, moins fournie.

## Pour toi
À ignorer, car les micro-frontends concernent de grandes équipes web, pas un profil data ou MLOps.

