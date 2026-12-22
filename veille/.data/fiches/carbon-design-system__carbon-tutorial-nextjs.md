---
schema: 1
depot: carbon-design-system/carbon-tutorial-nextjs
source_readme_sha: 0cede61f48d09f5d
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# carbon-design-system/carbon-tutorial-nextjs

> **Point de départ du tutoriel Carbon** avec Next.js 13, pour développeurs React.

## Le problème
Adopter un système de design demande d'apprendre ses composants et leur intégration dans le framework.

## Ce que ça fait vraiment
Sert de base au tutoriel Carbon React avec l'App Router.
Explique la création d'une application Next.js et les alias de chemins dans jsconfig.json.
Les instructions détaillées sont hors du README.

## Comment c'est branché
```mermaid
flowchart TD
  LY["app/layout.js"] --> PGE["app/page.js"]
  CSS["globals.css"] --> LY
  JS["jsconfig.json"] --> PGE
  NX["next.config.js"] --> LY
  PK["package.json"] --> NX
```

## Essayer
```bash
yarn create next-app
cd carbon-tutorial-nextjs
yarn dev
```

## Coût et pièges
Node et Yarn requis. Vise Next.js 13, et le dernier push date d'août 2024.

## Ce que ce n'est pas
Ce n'est pas la bibliothèque Carbon.
Ce n'est pas un gabarit à jour pour les versions récentes de Next.js.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : tutoriel front vieillissant, utile seulement si tu dois habiller une démo en Carbon.

