---
schema: 1
depot: DouyinFE/semi-design
source_readme_sha: 30cfaef88d21c728
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# DouyinFE/semi-design

> **Système de design React** de Douyin, avec thèmes et passerelle Figma.

## Le problème
Construire des écrans cohérents et garder maquettes et code alignés prend du temps.

## Ce que ça fait vraiment
Fournit plus de 80 composants React en TypeScript, avec accessibilité et internationalisation annoncées.
La logique est séparée dans `semi-foundation`.
Les thèmes se règlent par jetons de design.
Un plugin Figma transforme des maquettes en code.

## Comment c'est branché
```mermaid
flowchart TD
  ui["semi-ui"] --> found["semi-foundation"]
  ui --> icons["semi-icons"]
  site["src/templates"] --> ui
  content["content"] --> site
  cy["cypress/e2e"] --> ui
  mcp["ecosystem/semi-mcp"] --> ui
```

## Essayer
```bash
npm install @douyinfe/semi-ui
```

## Coût et pièges
Gratuit pour la bibliothèque ; licence à confirmer. Les services DSM et design vers code sont des outils séparés dont le README ne donne pas les conditions.

## Ce que ce n'est pas
Pas un outil pour tableaux de bord data prêt à l'emploi.
Réservé à React.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utile à un développeur front, mais une démo de modèle se fait plus vite avec un outil Python.

