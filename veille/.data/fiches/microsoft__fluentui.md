---
schema: 1
depot: microsoft/fluentui
source_readme_sha: 763a28150cd2873c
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

# microsoft/fluentui

> **Composants d'interface Microsoft** en React et Web Components, pour développeurs d'applications web.

## Le problème
Construire une interface cohérente et accessible au style Microsoft demande de nombreux composants à concevoir et maintenir.

## Ce que ça fait vraiment
Monorepo Nx regroupant React v9 (`@fluentui/react-components`), React v8 (`@fluentui/react`) et des Web Components, avec icônes, graphiques, sites de documentation et tests visuels. Les v8 et v9 se combinent pour une migration progressive.

## Comment c'est branché
```mermaid
flowchart TD
  WP["tools/workspace-plugin"] --> RC["packages/react-components"]
  IC["react-icons-mdl2"] --> R8["packages/react"]
  RC --> EX["packages/react-examples"]
  R8 --> EX
  EX --> DOC["apps/public-docsite"]
  RC --> VR["vr-tests-react-components"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux guides de démarrage de react.fluentui.dev.

## Coût et pièges
Gratuit. La licence n'est pas identifiée par GitHub : lire le fichier avant intégration. React Northstar est en fin de vie depuis juillet 2025.

## Ce que ce n'est pas
Pas une seule bibliothèque mais trois projets aux paquets distincts. Pour du neuf, ne pas partir de la v8.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf interface React alignée sur Microsoft 365, car ce n'est pas un outil de data ou d'IA.

