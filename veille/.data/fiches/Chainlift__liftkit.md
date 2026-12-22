---
schema: 1
depot: Chainlift/liftkit
source_readme_sha: 4bb2a751bc268d46
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Chainlift/liftkit

> **Système d'interface pour Next.js fondé sur des formules d'échelle et de couleur.**

## Le problème
Sans compétences de design, les proportions et espacements d'une interface sont incohérents.

## Ce que ça fait vraiment
Une commande copie des composants et leurs styles depuis un registre dans le projet.
Des formules règlent échelle, espacement et rampes de couleurs.
Les CSS inutilisés sont éliminés au build.

## Comment c'est branché
```mermaid
flowchart TD
  CJ["components.json"] --> RB["registry.js"]
  RB --> RJ["registry.json"]
  RJ --> BTN["button/index.tsx"]
  RJ --> CARD["card/index.tsx"]
  BTN --> CSS["liftkit-core.css"]
  PAGE["src/app/page.tsx"] --> BTN
```

## Essayer
```bash
npm install @chainlift/liftkit --save-dev
npx liftkit init
npm run add all
```

## Coût et pièges
Gratuit ; seul Next.js est pris en charge, et un tailwind.config.ts est requis.

## Ce que ce n'est pas
Pas prêt pour la production, selon ses auteurs : réécriture en cours autour de Base UI.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour l'instant, puisque les auteurs eux-mêmes le déconseillent en production.

