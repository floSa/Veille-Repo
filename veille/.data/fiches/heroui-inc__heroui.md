---
schema: 1
depot: heroui-inc/heroui
source_readme_sha: 3dae6d110b675ef3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: surveiller
---

# heroui-inc/heroui

> **Bibliothèque** de composants React avec styles séparés, documentation et guides pour assistants IA.

## Le problème
Construire une interface React cohérente à partir de zéro est long.

## Ce que ça fait vraiment
Le README se limite au chemin `packages/react/README.md`.
D'après l'arborescence : `packages/react` et `packages/styles` forment la bibliothèque.
Storybook et `apps/docs` montrent les composants ; des dossiers `skills` et `prompts` guident les assistants IA.

## Comment c'est branché
```mermaid
flowchart TD
  S["packages/styles"] --> R["packages/react"]
  R --> SB["packages/storybook"]
  R --> D["apps/docs"]
  P["prompts"] --> K["skills/heroui-react"]
  K --> D
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit sous Apache-2.0 d'après le catalogue. Suppose React et Node.

## Ce que ce n'est pas
Le README ne décrit ni les composants ni l'installation : juger sur le site de documentation.
Pas utilisable hors de React.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller seulement si tu écris des interfaces React assistées par IA ; la fiche manque de matière pour trancher.

